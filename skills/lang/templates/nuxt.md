# CLAUDE.md — Nuxt 3 (Vue 3)

## Project context
_Nuxt 3 application. Describe what it does._

## Stack
- Nuxt 3 (Vue 3 Composition API)
- TypeScript strict
- Tailwind v4 via `@nuxtjs/tailwindcss`
- pnpm
- Vitest + `@nuxt/test-utils`
- Pinia for shared state

## Setup
```bash
pnpm install
```

## Common tasks
```bash
pnpm dev          # :3000
pnpm build        # nuxt build
pnpm preview      # nuxt preview
pnpm typecheck    # vue-tsc
pnpm test
```

## Conventions
- **Composition API + `<script setup>`** only. No Options API in new components.
- **Auto-imports** — components, composables, utils are auto-imported. Don't add explicit imports for them.
- **Data fetching** — `useFetch` (with SSR) or `useAsyncData` for derived requests. Don't call `$fetch` directly in setup.
- **Server routes** — `server/api/*.ts` exporting `defineEventHandler`. Use H3 utilities (`getQuery`, `readBody`).
- **State** — Pinia stores in `stores/`. Auto-imported.
- **Env vars** — public in `runtimeConfig.public`, server in `runtimeConfig`.

## Where things live
- `pages/` — file-based routes.
- `components/` — auto-imported components.
- `composables/` — auto-imported composables (must start with `use`).
- `server/api/` — server routes.
- `stores/` — Pinia.
- `nuxt.config.ts` — modules, runtime config.

## Gotchas
- `useFetch` deduplicates on the server but re-runs on client navigation — pass a stable `key`.
- Don't access `window` / `document` outside `onMounted` or `if (import.meta.client)`.
- Auto-imports only work for default exports following naming conventions; non-conforming names need explicit imports.
- `useState` in Nuxt is SSR-safe global state, NOT React-style hook — don't confuse with Vue `ref`.
