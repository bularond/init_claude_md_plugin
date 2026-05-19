# CLAUDE.md — Express + MongoDB

## Project context
_Node.js HTTP API backed by MongoDB. Describe what it serves._

## Stack
- Node 22 LTS
- TypeScript strict
- Express 5
- Mongoose (or the native `mongodb` driver)
- zod for request validation
- pnpm
- vitest + supertest
- ESLint flat config + Prettier
- pino for structured logging

## Setup
```bash
pnpm install
cp .env.example .env
```

## Common tasks
```bash
pnpm dev          # tsx watch src/index.ts
pnpm build        # tsc
pnpm start        # node dist/index.js
pnpm test
pnpm lint
```

## Conventions
- **TypeScript strict** — no implicit any.
- **Validate at the boundary** — zod schemas for body / query / params before they hit services.
- **Layering** — `routes/` → `controllers/` → `services/` → `models/`. Controllers handle HTTP; services know nothing about req/res.
- **Errors** — central error middleware. Throw typed `AppError`; let middleware translate to JSON.
- **Mongoose** — define schemas with types; export `Model<DocT>` types. Use `lean()` for read-only queries (~3x faster).
- **Async/await only** — no callbacks. Wrap routes with an async error handler.
- **Env** — load with `dotenv`, validate with zod at startup (fail fast).

## Where things live
- `src/index.ts` — entry.
- `src/app.ts` — Express app setup.
- `src/routes/` — route definitions.
- `src/controllers/` — request handlers.
- `src/services/` — business logic.
- `src/models/` — Mongoose schemas.
- `src/middleware/` — auth, error handler, request logger.
- `src/lib/db.ts` — Mongo connection.

## Gotchas
- Mongoose `find` returns full documents — use `.lean()` when you don't need methods.
- Indexes don't auto-create in production. Run `Model.syncIndexes()` on deploy or manage explicitly.
- ObjectId casting failures throw at the model layer; validate IDs with zod before querying.
- Express 5 changed async error handling — unhandled async errors now propagate correctly; remove old try/catch wrappers if migrating.
- `req.body` is `undefined` without `express.json()` middleware; double-check on POST/PUT routes.
