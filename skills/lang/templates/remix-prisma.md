# CLAUDE.md — Remix + Prisma

## Project context
_Remix fullstack app with Prisma. Describe what it does._

(Note: Remix is converging into React Router v7 framework mode. If on v7, the same conventions apply with renamed exports.)

## Stack
- Remix v2 (or React Router v7 framework mode)
- React 18+, TypeScript strict
- Prisma 5 + Postgres
- Tailwind v3 / v4
- pnpm
- Vitest + Playwright
- zod for action input validation

## Setup
```bash
pnpm install
cp .env.example .env             # DATABASE_URL
pnpm prisma migrate dev
```

## Common tasks
```bash
pnpm dev                          # remix dev
pnpm build && pnpm start
pnpm prisma migrate dev --name <msg>
pnpm prisma generate
pnpm prisma studio
pnpm test
```

## Conventions
- **Loaders for reads, actions for writes.** Don't fetch in components — pass data via `useLoaderData`.
- **Forms over fetch.** Use `<Form method="post">` and let Remix handle the action + revalidation.
- **Validate action input with zod.** Return typed `json({ errors })` on failure; use `useActionData` for inline form errors.
- **Prisma client is a singleton** — `lib/db.server.ts` exports one instance to avoid exhausting connections during HMR.
- **`.server.ts` / `.client.ts` filename suffixes** enforce module boundaries.
- **Cookies / sessions** — `createCookieSessionStorage`. Don't hand-roll.
- **Migrations are checked in.** `prisma migrate dev` locally, `prisma migrate deploy` in CI.

## Where things live
- `app/routes/` — file-based routes.
- `app/lib/db.server.ts` — Prisma singleton.
- `app/lib/auth.server.ts` — session helpers.
- `app/components/` — UI.
- `prisma/schema.prisma` — schema.
- `prisma/migrations/` — generated migrations.

## Gotchas
- Without the `.server.ts` suffix on DB modules, Prisma may end up in the client bundle (and crash).
- `useLoaderData` is typed via `typeof loader` — make sure your loader has an explicit return type if generics get confused.
- Forgetting `prisma generate` after editing `schema.prisma` causes stale types.
- Remix's nested routing means parent loaders run on every child navigation — watch for waterfall N+1.
- `json()` is being phased out in v7 in favor of plain object returns; check your version's docs.
