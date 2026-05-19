# CLAUDE.md — Next.js Pages Router

## Project context
_Next.js app using the legacy Pages Router. (For new projects, prefer the App Router.)_

## Stack
- Next.js 14+ (Pages Router)
- React 18
- TypeScript strict
- Tailwind CSS
- pnpm
- Vitest + Playwright

## Setup
```bash
pnpm install
cp .env.example .env.local
```

## Common tasks
```bash
pnpm dev          # :3000
pnpm build
pnpm start
pnpm lint
pnpm test
```

## Conventions
- **Data fetching** — `getServerSideProps` for per-request, `getStaticProps` + `getStaticPaths` for ISR.
- **API routes** at `pages/api/*.ts`. Validate body with zod.
- **Layouts** — wrap in `_app.tsx` using the per-page layout pattern (`Page.getLayout`).
- **Head tags** — `next/head` per page.
- **Env vars** — `NEXT_PUBLIC_*` is exposed to client; everything else is server-only.
- **State** — keep server data in SWR or TanStack Query, not in local state.

## Where things live
- `pages/` — routes; one file = one route.
- `pages/api/` — API handlers.
- `pages/_app.tsx` — root wrapper.
- `pages/_document.tsx` — HTML shell.
- `components/`, `lib/`, `styles/`.

## Gotchas
- `getServerSideProps` runs on every request — heavy work belongs behind a cache.
- Don't import client-only libs into `getServerSideProps`; they'll crash on the server.
- The Image component requires `next.config.js` domain config for external hosts.
- Mixing App Router (`app/`) and Pages Router (`pages/`) in one project works but route precedence is subtle — pick one for new pages.
