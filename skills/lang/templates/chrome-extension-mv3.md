# CLAUDE.md — Chrome Extension (Manifest V3)

## Project context
_Chrome / Edge extension built on Manifest V3. Describe what it does._

## Stack
- Manifest V3
- TypeScript strict
- Vite + `@crxjs/vite-plugin` for HMR-friendly extension dev
- React (or Svelte) for popup / options pages
- Tailwind v4
- pnpm
- Vitest for utils; Playwright for end-to-end via the extension target

## Setup
```bash
pnpm install
```

## Common tasks
```bash
pnpm dev          # builds to dist/ with watch
pnpm build        # production bundle
# Load: chrome://extensions → Developer mode → Load unpacked → select dist/
```

## Conventions
- **Background = service worker** (no persistent background page). It can be killed at any time — persist state via `chrome.storage`, not in-memory.
- **Three contexts**: background (service worker), content scripts (page DOM), popup / options (extension pages). Communicate via `chrome.runtime.sendMessage` / `chrome.tabs.sendMessage`.
- **Type the messages** — define a union of message shapes; `switch` on `type` in receivers.
- **Permissions are zero-trust.** Request the minimum and use `optional_permissions` for sensitive scopes (request at runtime).
- **Content scripts run in an isolated world** — can't access page JS variables directly. Inject a script tag if you need the page's `window`.
- **Storage** — `chrome.storage.sync` (cross-device, 100KB cap) or `chrome.storage.local` (5MB, faster). Never `localStorage` (popups have separate origins).
- **Manifest is the source of truth**, not random imports. Update `manifest.json` for new content scripts / commands.

## Where things live
- `manifest.json` — extension manifest (V3).
- `src/background/index.ts` — service worker.
- `src/content/` — content scripts.
- `src/popup/` — popup UI.
- `src/options/` — options page.
- `src/lib/messaging.ts` — typed messaging helpers.
- `public/` — static icons / assets.

## Gotchas
- Service workers terminate after ~30s idle. Don't store anything important in module-level variables.
- MV3 blocks remote code; all JS must be bundled. No CDN loading.
- `chrome.scripting.executeScript` replaces the old `chrome.tabs.executeScript`.
- Updating `manifest.json` host permissions requires the user to re-approve.
- Web request blocking is gone — use `declarativeNetRequest` rules instead.
- Firefox supports MV3 with differences (`browser.*` namespace, persistent backgrounds allowed) — use `webextension-polyfill` if you want cross-browser.
