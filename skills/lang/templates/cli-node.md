# CLAUDE.md — CLI Tool (Node.js)

## Project context
_Command-line tool distributed via npm. Describe what it does._

## Stack
- Node 22 LTS (specified in `engines` and `.nvmrc`)
- TypeScript strict, ESM
- commander (or yargs) for argument parsing
- pnpm for development; the tool itself is consumed via `npx` / global install
- tsup for bundling to a single ESM file
- vitest
- picocolors + ora for UX (lighter than chalk + spinners)
- @inquirer/prompts for interactive flows
- zod for config validation

## Setup
```bash
pnpm install
```

## Common tasks
```bash
pnpm dev                       # tsx watch src/index.ts -- <args>
pnpm build                     # tsup to dist/
pnpm link --global             # try the binary locally
pnpm test
pnpm release                   # changesets + npm publish (or whatever release flow)
```

## Conventions
- **One binary entrypoint** declared in `package.json` `"bin"` field. Shebang `#!/usr/bin/env node` at top of the built file.
- **Use commander subcommands** for organization. Each command in its own file under `src/commands/`.
- **Exit codes matter.** `process.exit(0)` for success, non-zero for errors. Don't `throw` past the top level.
- **Distinguish stdout (data) from stderr (logs).** Users will pipe stdout; keep it clean and parseable.
- **Detect TTY** — disable colors / spinners when `!process.stdout.isTTY` (e.g., piped to a file).
- **Read config** — env vars > flags > config file > defaults. Validate with zod.
- **No top-level async crash** — wrap `main()` in `try/catch` and log nicely.
- **Bundle as ESM**, target Node 22. Include shebang via tsup `banner`.

## Where things live
- `src/index.ts` — entry; sets up commander and dispatches.
- `src/commands/<name>.ts` — one file per command.
- `src/lib/` — pure helpers.
- `src/ui/` — output formatting, spinners.
- `bin/` — optional shim if you don't put `bin` directly on dist.

## Gotchas
- ESM-only deps don't play with CommonJS consumers. Stay ESM end-to-end and declare `"type": "module"`.
- Don't depend on `cwd` — resolve paths relative to the script (`import.meta.url`) or take them as flags.
- Spinners (`ora`) hold the event loop active. Always `spinner.stop()` in error paths.
- Avoid huge dep trees: every dep is a download for users of your CLI.
- `--help` and `--version` should not require network or config file access.
