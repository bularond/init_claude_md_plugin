# CLAUDE.md — CLI Tool (Python)

## Project context
_Python command-line tool, installable via `uv tool install` or `pipx`. Describe what it does._

## Stack
- Python 3.12+
- **uv** for development; users install with `uv tool install` or `pipx`
- typer (recommended, type-driven CLI) — or click for more control
- rich for output, tables, progress bars
- pydantic v2 for config validation
- pytest
- ruff (lint + format), mypy strict
- `pyproject.toml` only — no `setup.py`

## Setup
```bash
uv sync
uv run <cli-name> --help        # try the entry point
```

## Common tasks
```bash
uv run <cli-name> <args>
uv run pytest
uv run ruff check . && uv run ruff format .
uv run mypy src
uv build                                        # build wheel + sdist
uv tool install --from . <cli-name>             # install locally
```

## Conventions
- **Entry point in `pyproject.toml`**:
  ```toml
  [project.scripts]
  mycli = "mycli.__main__:app"
  ```
  No standalone scripts; everything is reachable from the package.
- **Typer for the CLI surface.** Subcommands as functions; types become flags automatically.
- **`rich` for output**, but route status / logs through `stderr`; data results to `stdout`.
- **Respect piping** — disable colors when `not sys.stdout.isatty()`; `typer` / `rich` mostly handle this.
- **Configuration cascade**: CLI flags > env vars (prefix `MYCLI_`) > config file (TOML in `~/.config/mycli/`) > defaults.
- **Exit codes** — `typer.Exit(code=1)` on user errors; let unexpected exceptions bubble (typer prints a clean traceback).
- **Tests use `typer.testing.CliRunner`** for invocation; assert on stdout and exit code.

## Where things live
- `src/<package>/__main__.py` — typer app definition.
- `src/<package>/commands/` — one module per subcommand.
- `src/<package>/config.py` — pydantic config + file loading.
- `tests/`
- `pyproject.toml` — deps, entry point, tool config (ruff, mypy, pytest).

## Gotchas
- Don't use `print()` for errors — `typer.echo(..., err=True)` or `rich.print(..., file=sys.stderr)`.
- `uv tool install` and `pipx install` both create an isolated venv per tool — your CLI must declare all deps in `pyproject.toml`, no hidden imports.
- Single-file scripts can use PEP 723 inline metadata + `uv run script.py` — useful for hacky helpers but not for distributed CLIs.
- Importing heavy deps at module load slows `--help`. Lazy-import inside command functions.
