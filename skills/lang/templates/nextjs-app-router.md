# CLAUDE.md — Next.js App Router

## Project context
_Next.js application using the App Router. Describe what it does._

## Stack
- Next.js 15+ (App Router)
- React 19 with Server Components
- TypeScript strict
- Tailwind CSS v4
- pnpm
- Vitest (unit) + Playwright (e2e)
- Drizzle or Prisma for DB (pick one)

## Setup
```bash
pnpm install
cp .env.example .env.local
```

## Common tasks
```bash
pnpm dev          # next dev (turbopack), :3000
pnpm build        # next build
pnpm start        # production server
pnpm lint         # next lint
pnpm test         # vitest --run
pnpm e2e          # playwright test
```

## Conventions
- **Server Components by default.** Add `"use client"` only when you need state, effects, browser APIs, or event handlers.
- **Data fetching in Server Components** — `await fetch(...)` directly. Use `cache()` for memoization across the same request.
- **Mutations via Server Actions** (`"use server"`), not API routes. Trigger with `<form action={action}>` or `useTransition`.
- **Route Handlers** (`app/api/.../route.ts`) only for webhooks, public APIs, or non-form clients.
- **Loading / error UI** via `loading.tsx` and `error.tsx` colocated with the route.
- **Caching** — be explicit. Use `export const dynamic = 'force-dynamic'` or `revalidate = N` per route.
- **Env vars** — server-only secrets must NOT be prefixed `NEXT_PUBLIC_`. Validate with zod at startup.
- **Forms** — use `<form>` + Server Actions + `useActionState` for progressive enhancement.

## Where things live
- `app/` — routes, layouts, pages, server actions.
- `components/` — reusable UI; mark client components explicitly.
- `lib/` — DB client, validators, utilities.
- `app/api/` — only for webhooks / non-form HTTP endpoints.

## Gotchas
- `"use client"` cascades: anything imported into a client component becomes client.
- Don't `fetch` in a client component for initial data — pass it down from a Server Component.
- Cookies / headers are read-only in Server Components; mutate them in Server Actions or Route Handlers.
- Always re-validate with `revalidatePath` / `revalidateTag` after mutations.
