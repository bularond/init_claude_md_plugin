# CLAUDE.md — Cloudflare Workers

## Project context
_Cloudflare Worker. Describe what it serves._

## Stack
- TypeScript strict
- Wrangler for dev / deploy
- Hono as the router / framework (recommended)
- pnpm
- Vitest with `@cloudflare/vitest-pool-workers` for tests
- D1 (SQL), KV (key-value), R2 (object storage), Queues — as needed
- zod for validation

## Setup
```bash
pnpm install
pnpm dlx wrangler login
```

## Common tasks
```bash
pnpm dev                       # wrangler dev, local Miniflare
pnpm deploy                    # wrangler deploy
pnpm test                      # vitest
wrangler d1 execute <DB> --file=migrations/0001.sql
wrangler tail                  # production logs
```

## Conventions
- **Hono everywhere.** Don't hand-roll routing on raw `fetch`.
- **Bindings, not env vars** for D1 / KV / R2 / Queues. Declare in `wrangler.toml`; access via `c.env.<NAME>`.
- **Type bindings** in `worker-configuration.d.ts` (generate with `wrangler types`).
- **No Node APIs** unless you enable `nodejs_compat` flag — and even then, prefer Web standards (`fetch`, `URL`, `crypto`).
- **Long work** — push to Queues; `waitUntil` for fire-and-forget. CPU time is bounded (50ms free, 30s paid).
- **Caching** — `caches.default` for HTTP responses. Use Cache API or `fetch(..., { cf: { cacheTtl: ... } })`.
- **Secrets** — `wrangler secret put NAME`, never in `wrangler.toml`.

## Where things live
- `src/index.ts` — Worker entry.
- `src/routes/` — Hono route modules.
- `src/db/` — D1 schema + queries (Drizzle works well).
- `wrangler.toml` — bindings, routes, env config.
- `migrations/` — SQL for D1.

## Gotchas
- **No filesystem.** `fs` doesn't exist; use R2 or fetch.
- **No long-lived connections.** Each request is isolated; you can't keep a TCP connection around between invocations.
- Bundle size limit (1 MB free / 10 MB paid, gzipped). Watch deps.
- `Request.body` is a `ReadableStream` and can only be consumed once.
- `wrangler dev --remote` runs against real bindings; `--local` uses Miniflare. Test both before deploying.
- Module workers (`export default { fetch }`) only — Service Workers (`addEventListener("fetch")`) are legacy.
