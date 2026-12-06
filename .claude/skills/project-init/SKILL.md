---
name: project-initializer
description: Initializes a Python project environment and structure using uv package manager. Use when pyproject.toml does not exist or when the user asks to initialize or set up a new project.
---

# Python Project Initializer
## Purpose
Initialize a new Python project using `uv` with a standard `src/` layout, development tooling, tests, documentation, and Claude Code agent configuration.

## When to use
Use this skill when:
- The repository does not contain a pyproject.toml at the root.
- The user asks to initialize, bootstrap, or set up a Python project.
- The repository is intended to contain a Python package/application.

Do not use this skill if a `pyproject.toml` already exists unless the user explicitly asks to reinitialize the project.

## Target project structure
The project must use the `src/` layout:
```
<project-root>/
├── src/
│   └── <package_name>/
│       └── __init__.py
│
├── tests/
│   ├── unit/
│
├── .claude/
│   ├── skills/
│   ├── agents/
│   └── docs/
│       ├── architecture/
│       └── decisions/
│
├── .gitignore
├── CLAUDE.md
├── README.md
├── pyproject.toml
└── uv.lock
```

`<package_name>` must be the Python-compatible version of the project name. For example:

```
Project name: my-ai-agent
Package name: my_ai_agent
```

## Initialization
### Step 1 - Initialize the project with uv
- Use `Python 3.12` unless the user explicitly requests a different version.
- Use `--package` explicitly because the project must use the `src/<package_name>/` package layout.

```bash
uv init --package --python 3.12
```

If the project name needs to be specified:

```bash
uv init --package --python 3.12 <project-name>
```

Do not use:

```bash
uv init --python 3.12
```

### Verify
Confirm that:

```
pyproject.toml
src/<package_name>/
```

exist.

### Step 2 - Create the virtual environment

```bash
uv venv .venv
```

Do not install packages using `pip`. Use `uv add` / `uv sync`.

### Step 3 - Create the project directories

Create:

```
src/<package_name>/
tests/unit/
.claude/skills/
.claude/agents/
.claude/docs/architecture/
```

Do not create unnecessary directories before they are needed. If some directories already exist, do not recreate them.

### Step 4 - Create the initial package
Ensure the package contains:

```
src/<package_name>/__init__.py
```

If the package already exists because of `uv init --package`, do not recreate it.

### Step 5 - Add development dependencies
Use `uv add --dev` for development tools.

At minimum:

```bash
uv add --dev pytest ruff ty
```

Do not manually edit dependency versions unless required.

### Step 6 - Configure `pyproject.toml`
Configure:

- Python version: `>=3.12`
- Ruff formatter
- Ruff linter
- `ty`
- pytest

Recommended Ruff configuration:

```toml
[tool.ruff]
line-length = 88
target-version = "py312"

[tool.ruff.format]
quote-style = "double"

[tool.ruff.lint]
select = ["E", "F", "I", "B", "UP", "SIM"]

[tool.pytest.ini_options]
testpaths = ["tests"]

[tool.ty]
python-version = "3.12"
```

Preserve existing configuration if any exists. Do not overwrite unrelated settings.

### Step 7 - Configure `.gitignore`
Before creating `.gitignore`:

1. Read `references/python.gitignore`.
2. Use its contents as the base `.gitignore`.
3. Add project-specific entries only if needed. 
4. Do not replace the reference template with an independently generated one.

### Step 7 - Verify the project
Run:

```bash
uv sync
```

Then:

```bash
uv run ruff format --check .
uv run ruff check .
uv run ty check
uv run pytest -x -q
```

Fix any errors before considering initialization complete.

## Completion criteria
The project is initialized only when all of the following are true:

- `pyproject.toml` exists at the repository root.
- The project uses the `src/<package_name>/` layout.
- `.venv` exists.
- `uv.lock` exists.
- `tests/` exists with unit/ directories.
- `.claude/docs/` exists.
- `.claude/skills/` exists.
- `.claude/agents/` exists.
- `CLAUDE.md` exists.
- `.gitignore` exists.
- Ruff formatting passes.
- Ruff linting passes.
- `ty` passes.
- pytest passes.
- No secrets are committed.

## Important rules
- Use `uv` for all Python package and environment management.
- Do not use `pip install`.
- Do not use the flat `main.py` layout.
- Do not overwrite existing project configuration.
- Do not add dependencies unless they are required.
- Prefer the smallest project structure that satisfies the requirements.
- Verify every major initialization step before proceeding.
