# CLAUDE.md — GitHub Action (JavaScript / TypeScript)

## Project context
_Custom GitHub Action distributed via this repo. Describe what it does._

## Stack
- TypeScript strict, ESM
- Node 20 runner (current GitHub Actions default)
- `@actions/core`, `@actions/github`, `@actions/exec` as needed
- pnpm for dev; the action consumer doesn't install deps (bundle is committed)
- `@vercel/ncc` to bundle to a single `dist/index.js`
- vitest

## Setup
```bash
pnpm install
```

## Common tasks
```bash
pnpm build         # ncc build src/index.ts -o dist --source-map
pnpm test
pnpm package       # build + check `dist/` is up to date (CI gate)
```

## Conventions
- **Commit `dist/`.** Action consumers fetch the repo at a tag — they don't run `npm install`. CI must verify `dist/` matches source.
- **`action.yml` is the public contract** — inputs, outputs, runtime. Treat it like an API.
- **Use `core.getInput` / `core.setOutput`**, never `process.env.INPUT_*` directly.
- **Mask secrets** with `core.setSecret(value)` so they don't leak in logs.
- **Annotations** — `core.warning(msg, { file, startLine })` to surface findings in the PR UI.
- **Pin third-party actions to SHAs** in your own consumer workflows (not floating tags) for supply-chain safety.
- **Release as tags** — `v1.2.3` immutable + a moving `v1` major-tag alias for "track latest 1.x".

## Where things live
- `action.yml` — action manifest.
- `src/index.ts` — entry. Calls `run()`; catches and `core.setFailed(...)`.
- `src/lib/` — helpers.
- `dist/` — bundled, committed.
- `.github/workflows/test.yml` — runs the action on PRs.
- `.github/workflows/check-dist.yml` — fails CI if `dist/` is stale.

## Gotchas
- **Forgetting to rebuild `dist/`** is the #1 broken-action bug. Add a CI check that diffs after `pnpm build`.
- The `${{ github.token }}` has limited permissions by default — request scopes via `permissions:` in your test workflows.
- Don't read large files into memory; runners have limited RAM.
- Composite actions and Docker actions are alternatives — Docker for non-Node tools, composite for shell-glue. JS is fastest to start.
- Inputs are always strings; cast to numbers / booleans yourself (`core.getBooleanInput`).
