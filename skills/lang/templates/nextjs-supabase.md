# CLAUDE.md — Next.js + Supabase

## Project context
_Next.js App Router frontend with Supabase as backend (Postgres + Auth + Storage)._

## Stack
- Next.js 15 App Router
- React 19 Server Components
- TypeScript strict
- Supabase: Postgres, Auth, Storage, RLS
- `@supabase/ssr` for cookie-based auth across server / client
- Tailwind v4
- pnpm
- Vitest + Playwright
- Optional: Drizzle on top of Supabase for typed queries

## Setup
```bash
pnpm install
cp .env.example .env.local        # NEXT_PUBLIC_SUPABASE_URL, NEXT_PUBLIC_SUPABASE_ANON_KEY, SUPABASE_SERVICE_ROLE_KEY
supabase start                    # local stack (Docker)
supabase db push                  # apply schema
```

## Common tasks
```bash
pnpm dev                          # :3000
supabase db diff -f <name>        # generate migration
supabase db push
supabase gen types typescript --local > types/supabase.ts
pnpm build
pnpm test
```

## Conventions
- **Two Supabase clients**: server (`createServerClient` from `@supabase/ssr`, reads cookies) and browser (`createBrowserClient`). Never use one in the other context.
- **RLS is mandatory.** Every table has policies. Don't rely on app-layer authorization.
- **Service role key is server-only.** Never expose it to the client; never use it in Server Components rendered for users.
- **Auth flow** — middleware refreshes session cookies (`utils/supabase/middleware.ts`). Without it, server-side auth state goes stale.
- **Mutations** via Server Actions calling the server Supabase client. Then `revalidatePath`.
- **Generated types** from your schema; regenerate after every migration.
- **Storage** — public buckets for public assets; signed URLs for private files. Never proxy via the API server.

## Where things live
- `app/` — routes, layouts, actions.
- `utils/supabase/server.ts` — server client factory.
- `utils/supabase/client.ts` — browser client factory.
- `utils/supabase/middleware.ts` — session refresh.
- `middleware.ts` — wires middleware to all routes except static.
- `supabase/migrations/` — SQL migrations.
- `types/supabase.ts` — generated types.

## Gotchas
- Forgetting the middleware breaks auth silently in production.
- `cookies()` in Server Components is read-only; mutating cookies must happen in Server Actions or Route Handlers.
- RLS policies that depend on `auth.uid()` won't work for service-role queries — they bypass RLS entirely.
- Realtime subscriptions only work in client components (require a browser client).
- `supabase db push` applies migrations to the linked remote — sanity-check the diff before running on production.
