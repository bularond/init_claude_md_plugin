# CLAUDE.md — MCP Server (TypeScript)

## Project context
_Model Context Protocol server exposing tools / resources / prompts to MCP clients (e.g., Claude Desktop, Claude Code). Describe what it provides._

## Stack
- Node 22 LTS
- TypeScript strict, ESM
- `@modelcontextprotocol/sdk`
- pnpm
- zod for tool input schemas
- vitest
- tsup for bundling
- stdio transport (default for client integrations); HTTP / SSE for remote servers

## Setup
```bash
pnpm install
```

## Common tasks
```bash
pnpm dev                       # tsx watch src/index.ts (use MCP inspector to drive)
pnpm build                     # tsup
pnpm test
pnpm inspect                   # npx @modelcontextprotocol/inspector node dist/index.js
```

## Conventions
- **One server, many capabilities.** Register tools / resources / prompts via the SDK's high-level API.
- **Tools = side effects, Resources = readable data, Prompts = templated user-invokable workflows.** Pick the right primitive.
- **Input schemas in zod.** The SDK converts them to JSON Schema for the client. Always describe each field.
- **Tool descriptions are critical** — the LLM picks tools based on them. Be specific about when to call and what the inputs / outputs look like.
- **Errors are content, not throws** — return `{ content: [...], isError: true }`. Unhandled throws crash the server.
- **stdout is the protocol channel.** Never `console.log` to stdout in stdio transport; use `console.error` for diagnostics.
- **Long-running tools** — return progress notifications if you can; clients will show them.
- **No side effects at module load.** Initialize lazily so `--help` and inspector connections stay snappy.

## Where things live
- `src/index.ts` — `Server` instance, transport wiring.
- `src/tools/` — one tool per file, exporting a registration function.
- `src/resources/` — resource handlers.
- `src/prompts/` — prompt templates.
- `src/lib/` — shared helpers, API clients.

## Gotchas
- **Never `console.log` on stdio transport.** It corrupts the protocol stream. Use `console.error` (stderr).
- The Claude Desktop config (`claude_desktop_config.json`) needs an absolute path to your built file.
- Schema changes are seen by the client only after reconnect.
- If the server hangs on shutdown, you're holding a non-daemon timer / socket — clean up in a `SIGTERM` handler.
- HTTP / SSE transport requires explicit CORS and session handling; stdio doesn't.
- Tool names must be stable: changing a name is a breaking change for any client that has cached the tool list.
