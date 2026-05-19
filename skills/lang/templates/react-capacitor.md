# CLAUDE.md — React + Capacitor (Mobile)

## Project context
_Cross-platform mobile app: React web shell wrapped in native iOS / Android via Capacitor._

## Stack
- React 19 + Vite + TypeScript strict
- Capacitor 6 (`@capacitor/core`, `@capacitor/cli`, platform packages)
- Tailwind CSS
- pnpm
- Vitest for web logic; native testing per platform
- Ionic components optional (`@ionic/react`) for native-feel UI

## Setup
```bash
pnpm install
npx cap add ios       # macOS only
npx cap add android
```

## Common tasks
```bash
pnpm dev                              # Vite, run in browser for fast iteration
pnpm build && npx cap sync            # build web + copy to native projects
npx cap open ios                      # open Xcode
npx cap open android                  # open Android Studio
npx cap run ios --livereload --external
```

## Conventions
- **Develop the UI in the browser**, test native features on a device. Don't `cap sync` for every change.
- **Use Capacitor plugins** for native APIs (`@capacitor/camera`, `@capacitor/preferences`, `@capacitor/filesystem`). Don't write JS bridges by hand.
- **Platform checks** — `Capacitor.getPlatform()` returns `'web' | 'ios' | 'android'`. Branch features cleanly.
- **Storage** — `@capacitor/preferences` (key-value) or SQLite via community plugin. Don't use `localStorage` for sensitive data.
- **Routing** — React Router with hash routing or memory routing if running offline.

## Where things live
- `src/` — React app (same as web).
- `ios/` — Xcode project. Commit it; treat native code as first-class.
- `android/` — Android Studio project.
- `capacitor.config.ts` — app id, scheme, plugin config.

## Gotchas
- After installing a Capacitor plugin, run `npx cap sync` AND rebuild the native project.
- iOS requires a Mac and Xcode; signing certificates are app-specific.
- WebView differences: iOS = WKWebView, Android = Chrome. Test both for layout edge cases.
- `viewport-fit=cover` + `env(safe-area-inset-*)` for notches.
- Live reload over LAN: phone and dev machine on the same network; check firewall.
