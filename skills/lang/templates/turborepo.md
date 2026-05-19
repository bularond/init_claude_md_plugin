# CLAUDE.md — Monorepo (Turborepo)

## Project context
_Monorepo managed by Turborepo + pnpm workspaces. Describe what's in it._

## Stack
- pnpm workspaces (declared in `pnpm-workspace.yaml`)
- Turborepo for task orchestration + caching
- TypeScript with project references
- Shared `tsconfig`, `eslint`, `prettier` configs as workspace packages
- Vitest

## Setup
```bash
pnpm install                    # installs all workspaces
```

## Common tasks
```bash
pnpm dev                        # turbo run dev (parallel across affected packages)
pnpm build                      # turbo run build (cached)
pnpm test                       # turbo run test
pnpm lint                       # turbo run lint
pnpm typecheck                  # turbo run typecheck
pnpm turbo prune --scope=<app>  # produce a deploy-ready subgraph
```

## Conventions
- **Two top-level folders**: `apps/` (deployables) and `packages/` (shared libs). Never import from `apps/*` in `packages/*`.
- **Internal packages export source TS**, not built JS. Set `"main": "./src/index.ts"` and `"types": "./src/index.ts"`; let consuming apps' bundlers compile.
- **Strict dependency declarations.** If a package uses lodash, it depends on lodash — no leaning on a sibling's transitive deps.
- **`turbo.json` pipeline** defines task dependencies (`build` depends on `^build` of upstream packages). Define inputs / outputs precisely for cache hits.
- **Remote cache** (Vercel or self-hosted) once the team is >1; it pays back immediately.
- **Codegen output is `outputs` in turbo.json**, not committed.
- **Versioning** — Changesets (`@changesets/cli`) for published packages.

## Where things live
- `apps/<name>/` — deployable apps.
- `packages/<name>/` — shared libraries.
- `packages/config-eslint/`, `packages/config-tsconfig/` — shared configs.
- `turbo.json` — task pipeline.
- `pnpm-workspace.yaml` — workspace globs.

## Gotchas
- `turbo` caches based on declared `inputs` — if you forget to include a config file, stale cache hits ship broken code.
- Internal packages with type-only `main` work in dev but break if someone tries `node ./packages/foo`; document the build target.
- `pnpm install` at the root, never in a subpackage (creates orphan lockfiles).
- Don't run `pnpm <task>` directly when you mean `pnpm turbo run <task>` — you'll bypass the cache.
- TS project references and Turbo pipelines duplicate the dependency graph — keep them in sync or one will lie.
