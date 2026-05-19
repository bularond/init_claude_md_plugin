# CLAUDE.md — FastAPI + React SPA

## Project context
_Two-tier app: FastAPI backend, React SPA frontend. They live in one repo._

## Stack
- **Backend**: Python 3.12+, uv, FastAPI, SQLAlchemy 2.0 async, Alembic, Pydantic v2, ruff, pytest.
- **Frontend**: React 19, Vite, TypeScript strict, Tailwind v4, pnpm, Vitest + RTL.
- **Shared**: OpenAPI for type generation; auth via JWT or cookie sessions.
- Reverse proxy (nginx / Caddy) in prod fronts both, or backend serves built frontend.

## Setup
```bash
# Backend
cd backend && uv sync && uv run alembic upgrade head

# Frontend
cd frontend && pnpm install
```

## Common tasks
```bash
# Backend (from backend/)
uv run fastapi dev app/main.py        # :8000
uv run pytest
uv run ruff check . && uv run ruff format .

# Frontend (from frontend/)
pnpm dev                                # :5173, proxies /api to :8000
pnpm test
pnpm build                              # dist/
pnpm gen:types                          # openapi-typescript on http://localhost:8000/openapi.json
```

## Conventions
- **Two folders, two package managers.** `backend/` is uv; `frontend/` is pnpm. Don't mix.
- **API contract is OpenAPI** — generated from FastAPI. Frontend types come from `openapi-typescript` against the live `/openapi.json`. Regenerate after backend changes.
- **CORS in dev only.** In prod, frontend is served from same origin (via reverse proxy) so CORS is moot.
- **Vite dev proxy** — `vite.config.ts` proxies `/api` to backend. Frontend code always calls `/api/...`, never absolute URLs.
- **Auth** — HTTP-only cookies (recommended) or short-lived JWT in memory + refresh cookie. Never store tokens in localStorage.

## Where things live
- `backend/app/` — FastAPI app (see fastapi-postgres conventions).
- `frontend/src/` — React app (see react-vite-tailwind conventions).
- `frontend/src/api/` — typed API client.
- `frontend/src/types/api.ts` — generated from OpenAPI.

## Gotchas
- Type drift: forgetting to regenerate types after backend API changes leads to silent type holes. Add `pnpm gen:types` to a predev hook or CI.
- Don't commit generated types — generate in CI / postinstall.
- `uvicorn --reload` watches Python files; if you change `.env`, restart manually.
- In production, decide whether FastAPI serves the SPA (`StaticFiles` mount on `/`) or a reverse proxy handles it. Mixing both breaks history-mode routing.
