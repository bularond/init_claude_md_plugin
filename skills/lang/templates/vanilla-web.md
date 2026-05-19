# CLAUDE.md — Vanilla HTML / CSS / JS

## Project context
_Static site or small app with no build step. Describe what it does._

## Stack
- HTML5, modern CSS (no preprocessor by default)
- JavaScript ES2022+ with native ES modules
- No framework, no bundler
- Optional: Prettier for formatting, esbuild for production minification

## Setup
```bash
# Nothing to install. To serve locally:
npx serve .       # or: python3 -m http.server
```

## Common tasks
```bash
npx serve .                              # dev server with proper MIME types
npx esbuild src/main.js --bundle         # optional: bundle for production
npx prettier --write .                   # format
```

## Conventions
- **ES modules everywhere.** `<script type="module" src="...">`. No global script tags except for explicit polyfills.
- **CSS** — single stylesheet or component-scoped via CSS layers (`@layer`). Use custom properties for theming.
- **No frameworks unless justified.** Reach for vanilla `<dialog>`, `<details>`, native form validation, View Transitions API, etc., first.
- **Progressive enhancement** — site should be usable without JS where possible.
- **Accessibility** — semantic HTML, label every form control, test with keyboard.
- **Don't reach for npm by default.** Most needs are in the platform now.

## Where things live
- `index.html` — entry.
- `styles/` — CSS files.
- `scripts/` or `src/` — JS modules.
- `assets/` — images, fonts.

## Gotchas
- ES modules require a server (not `file://`) due to CORS.
- `localStorage` / `fetch` need an origin — won't work from disk.
- Cache busting: append `?v=N` query strings to script / style URLs on deploy, or hash filenames with esbuild.
- `<script type="module">` is deferred by default; don't add `defer` redundantly.
