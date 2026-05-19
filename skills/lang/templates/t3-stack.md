# CLAUDE.md — T3 Stack

## Project context
_T3 app: Next.js + tRPC + Prisma + NextAuth + Tailwind + TypeScript. Describe what it does._

## Stack
- Next.js 15 App Router
- TypeScript strict (no `any`)
- tRPC v11 (typed RPC between client and server)
- Prisma 5 + Postgres
- NextAuth v5 (Auth.js)
- Tailwind v4
- pnpm
- zod for input validation (paired with tRPC)
- TanStack Query (under the tRPC client)

## Setup
```bash
pnpm install
cp .env.example .env
pnpm prisma migrate dev
```

## Common tasks
```bash
pnpm dev
pnpm prisma migrate dev --name <msg>
pnpm prisma studio
pnpm typecheck
pnpm lint
pnpm build
```

## Conventions
- **All server logic goes through tRPC routers.** Don't add `app/api/*` route handlers except for webhooks or non-tRPC clients.
- **zod schemas** are the source of truth for input / output. Reuse them on the client for form validation.
- **`publicProcedure` vs `protectedProcedure`** — `protectedProcedure` enforces `ctx.session.user`. Never check auth inside a public procedure.
- **Server Components fetch via the server-side tRPC caller** (`api.post.list()`), not via HTTP. Client components use `api.post.list.useQuery()`.
- **Env validation** — `src/env.js` validates at build time. Add new env vars there or they won't work in production.
- **Prisma singleton** in `src/server/db.ts`.

## Where things live
- `src/app/` — Next.js routes (App Router).
- `src/server/api/routers/` — tRPC routers, one per domain.
- `src/server/api/root.ts` — router composition.
- `src/server/api/trpc.ts` — context, procedures, middleware.
- `src/server/auth/` — NextAuth config.
- `src/server/db.ts` — Prisma client.
- `src/trpc/` — client-side tRPC setup.
- `src/env.js` — zod-validated env.

## Gotchas
- Forgetting to add an env var to `src/env.js` makes it silently `undefined` in production.
- `protectedProcedure` doesn't auto-redirect; it throws `UNAUTHORIZED`. Handle on the client (TanStack Query `error`).
- Mixing the Server Component tRPC caller and React Query in the same component duplicates fetches — prefer one per component.
- The `app/api/trpc/[trpc]/route.ts` Route Handler is required; don't delete it.
- Don't import server-only modules into client components — Next.js' build will fail with cryptic errors.
