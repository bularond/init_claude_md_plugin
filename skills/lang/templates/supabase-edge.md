# CLAUDE.md — Supabase Edge Functions

## Project context
_Server-side functions running on Supabase's Deno runtime. Describe what they do._

## Stack
- Deno (latest)
- TypeScript
- Supabase CLI for local dev and deploy
- `@supabase/supabase-js` for DB / auth access
- zod for input validation

## Setup
```bash
supabase init             # if not already
supabase login
supabase link --project-ref <ref>
```

## Common tasks
```bash
supabase functions new <name>
supabase functions serve <name> --env-file ./supabase/.env.local
supabase functions deploy <name>
supabase functions logs <name> --tail
```

## Conventions
- **Each function is one HTTP entry point.** `Deno.serve(async (req) => { ... })`.
- **Validate input with zod** before doing work. Return 400 on schema failure.
- **CORS** — handle `OPTIONS` and set `Access-Control-Allow-*` headers explicitly. There's no framework middleware.
- **Use the user's JWT, not the service role**, for actions on behalf of a user. Pass `Authorization` header into the Supabase client to respect RLS.
- **Secrets** via `Deno.env.get(...)`. Set with `supabase secrets set KEY=value`. Never commit them.
- **Imports** — pinned URLs from `esm.sh` or `jsr`. Add an import map (`deno.json`) so versions live in one place.

## Where things live
- `supabase/functions/<name>/index.ts` — handler.
- `supabase/functions/_shared/` — code shared across functions (CORS helpers, types).
- `supabase/config.toml` — project config.
- `deno.json` — import map, formatter / linter config.

## Gotchas
- The Edge runtime is **Deno**, not Node. Many npm packages work via `npm:` specifier but not all.
- Cold starts are real — keep functions lean. No heavy init at module scope.
- Function names must match the folder name exactly.
- `service_role` key bypasses RLS — only use it for trusted server-only operations.
- Function logs are noisy — structure with `JSON.stringify({...})` so they're greppable in the dashboard.
