# CLAUDE.md — Astro

## Project context
_Content-first site (blog, docs, marketing) using Astro. Describe what it covers._

## Stack
- Astro 5+ (Islands Architecture)
- TypeScript strict
- Tailwind v4 (or vanilla CSS — Astro doesn't force you)
- pnpm
- MDX for rich content
- Vitest for unit tests
- Optional: React / Vue / Svelte islands as needed

## Setup
```bash
pnpm install
```

## Common tasks
```bash
pnpm dev          # astro dev, :4321
pnpm build        # static output to dist/ by default
pnpm preview
pnpm check        # astro check (type-checks .astro files)
```

## Conventions
- **Zero JS by default.** Only hydrate islands when needed: `client:load`, `client:idle`, `client:visible`, `client:media`.
- **Content Collections** — typed Markdown / MDX under `src/content/`, schema in `src/content/config.ts`.
- **Use the lightest framework per island.** Don't pull in React just to render a button.
- **Server endpoints** — `src/pages/**/*.ts` exporting `GET`/`POST` for APIs (when output mode is `server` or `hybrid`).
- **Images** — `astro:assets`'s `<Image />` for automatic optimization.

## Where things live
- `src/pages/` — file-based routes; `.astro`, `.md`, `.mdx`, `.ts`.
- `src/components/` — Astro and framework components.
- `src/content/` — typed content collections.
- `src/layouts/` — reusable page shells.
- `public/` — static assets, served as-is.
- `astro.config.mjs` — integrations, output mode, adapter.

## Gotchas
- `.astro` components run on the server only; their `<script>` tags execute on the client.
- Without a `client:` directive, your React / Svelte component renders as static HTML.
- Switch `output: 'server'` (or `hybrid`) and add an adapter (Node, Cloudflare, Vercel) for dynamic routes.
- Content Collections schema changes require restarting the dev server.
