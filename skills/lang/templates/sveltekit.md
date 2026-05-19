# CLAUDE.md — SvelteKit

## Project context
_SvelteKit app. Describe what it does._

## Stack
- Svelte 5 (runes API)
- SvelteKit 2+
- TypeScript strict
- Tailwind v4
- pnpm
- Vitest + Playwright
- Adapter: `@sveltejs/adapter-auto` (or explicit: node / vercel / cloudflare)

## Setup
```bash
pnpm install
```

## Common tasks
```bash
pnpm dev          # :5173
pnpm build
pnpm preview
pnpm check        # svelte-check
pnpm test         # vitest --run
pnpm test:e2e     # playwright
```

## Conventions
- **Svelte 5 runes** — `$state`, `$derived`, `$effect`, `$props`. Don't use legacy `let` reactivity for new components.
- **Routing** — file-based under `src/routes/`. `+page.svelte` is the UI, `+page.server.ts` is server-only data / actions.
- **Data loading** — `load` in `+page.server.ts` (server) or `+page.ts` (universal). Avoid fetching in components.
- **Form actions** — `export const actions` in `+page.server.ts`. Submit with `use:enhance` for progressive enhancement.
- **Env vars** — `$env/static/private`, `$env/static/public`, `$env/dynamic/*`. Static is preferred (tree-shakeable).
- **Type safety** — `App.Locals`, `App.PageData` in `src/app.d.ts`.

## Where things live
- `src/routes/` — pages and endpoints.
- `src/lib/` — reusable code; `$lib` alias.
- `src/lib/server/` — server-only modules; can't be imported into client code.
- `src/hooks.server.ts` — auth, request middleware.
- `src/app.d.ts` — ambient types.

## Gotchas
- Don't import `$lib/server/*` into `+page.svelte` — build will fail.
- `+page.ts` runs on both server and client; `+page.server.ts` only on server.
- Runes only work in `.svelte` and `.svelte.ts` files.
- `form` actions return JSON or a redirect; don't return arbitrary objects from non-form endpoints — use `+server.ts` for that.
