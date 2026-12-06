# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

```bash
# Install / sync all dependencies (including dev)
uv sync

# Run all tests
uv run pytest -x -q

# Run a single test file
uv run pytest tests/unit/test_example.py -x -q

# Run a single test by name
uv run pytest -k "test_name" -x -q

# Lint
uv run ruff check .

# Auto-fix lint issues
uv run ruff check --fix .

# Format
uv run ruff format .

# Type check
uv run ty check
```

## Architecture

- **Layout**: `src/` package layout — all application code lives under `src/project_a/`.
- **Package manager**: `uv` — never use `pip install`. Add dependencies with `uv add`, dev dependencies with `uv add --dev`.
- **Tests**: `tests/unit/` — pytest, run from the repo root.
- **Type checking**: `ty` (configured in `pyproject.toml` under `[tool.ty.environment]`).
- **Linting & formatting**: `ruff` — line length 88, rules: E, F, I, B, UP, SIM. Double quotes.

## Rules

- Python ≥ 3.12. Use modern syntax: `type` aliases, `X | Y` unions, `match` statements where appropriate.
- Run `uv run ruff format .`, `uv run ruff check .`, `uv run ty check`, and `uv run pytest -x -q` before considering any task complete.
