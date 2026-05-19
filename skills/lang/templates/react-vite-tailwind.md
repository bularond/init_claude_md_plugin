# CLAUDE.md — React + Vite + Tailwind

## Project context
_Single-page React app. Describe what it does and who uses it._

## Stack
- React 19 + TypeScript (strict mode)
- Vite 6 — dev server and build
- Tailwind CSS v4 (CSS-first config in `index.css`)
- pnpm for package management
- Vitest + React Testing Library
- ESLint flat config + Prettier
- React Router (if multi-page SPA)

## Setup
```bash
pnpm install
```

## Common tasks
```bash
pnpm dev              # Vite dev server (default :5173)
pnpm test             # Vitest watch mode
pnpm test --run       # Single test run (use this for CI / agents)
pnpm lint             # ESLint
pnpm format           # Prettier write
pnpm build            # Production build to dist/
pnpm preview          # Preview built bundle
```

## Conventions
- **TypeScript strict** — no `any`, prefer `unknown` and narrow.
- **Components** in `src/components/`, one component per file, PascalCase.
- **Hooks** in `src/hooks/`, prefix with `use`.
- **State** — local first; lift only when needed. For shared state prefer Zustand or React context over Redux.
- **Data fetching** — TanStack Query for server state. Don't put server data in `useState`.
- **Styling** — Tailwind utility classes inline. Extract `@apply` only for true repetition. No CSS-in-JS.
- **Imports** — absolute paths via `@/` alias (configured in `vite.config.ts` and `tsconfig.json`).
- **Tests** — colocate as `Foo.test.tsx` next to `Foo.tsx`. Test behavior, not implementation.

## Where things live
- `src/main.tsx` — entry, mounts React root.
- `src/App.tsx` — top-level component / router.
- `src/components/` — UI components.
- `src/hooks/` — custom hooks.
- `src/lib/` — non-React utilities, API clients.
- `index.css` — Tailwind import + CSS variables.

## Gotchas
- Vite HMR can leave stale state. Hard refresh after changing context providers.
- Don't import server-only code (Node APIs) into client components.
- Tailwind v4 uses `@import "tailwindcss"` not the old `@tailwind` directives.
