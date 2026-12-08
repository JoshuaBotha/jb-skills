# Repo conventions section

The section `jb-skills-init-repo` writes into the repo's agent instructions file. Write the part between the markers. Drop the **Python** block if the repo has no Python, and keep only the line that matches the Python kind, without its `(tool)` or `(package)` label. Don't add anything that only restates this template; project-specific facts go in the **Commands** list after it.

<!-- section starts -->
## Repo conventions

### Tools

- Tool versions are pinned in `mise.toml`, which is committed. Run tools through mise (`mise run`, `mise exec --`, or its shims). Don't install project tools globally, and don't use brew, pyenv, nvm, asdf or tfenv for this repo's tool versions.
- After cloning: `mise install`, then `mise run setup`.

### Tasks

- Tasks are executable bash files with no extension in `.mise/tasks/`. The path is the task name: `.mise/tasks/test/unit` is `test:unit`, and `.mise/tasks/test/_default` is `test`. Don't add inline `[tasks]` to `mise.toml`.
- Every task starts with `#!/usr/bin/env bash`, then its `#MISE description="..."` line (plus `depends`, `alias`, `sources`/`outputs` or `env` where useful), then `set -euo pipefail` and `cd "$MISE_PROJECT_ROOT"`.
- Declare flags and arguments with `#USAGE` lines and read them from `$usage_<name>`; don't parse `$1` by hand or use `getopts`. A task that only forwards extra arguments to one tool (for example pytest) may pass `"$@"` and say so in its description.
- Order tasks with `#MISE depends=[...]` rather than calling `mise run` inside a task.
- Keep each task small and single-purpose; compose bigger ones with `depends` (`check` is lint plus test).

### CI

- CI runs mise tasks (`mise run check`), so a local `mise run <task>` reproduces it. Don't put build or test commands directly in workflow YAML: add a task and call it.
- Tools are installed with `jdx/mise-action`. Steps that aren't mise tasks (checkout, caches, credentials, artifact upload) are GitHub-native, and a comment says why when it isn't obvious.
- Actions are pinned to a commit SHA with the tag in a trailing comment; Dependabot bumps both.

### Python

- uv only: never `pip`, `python -m venv`, `virtualenv`, `poetry` or `pipenv`, and no `requirements.txt` (use `uv export` if an external system needs one).
- Change dependencies with `uv add` / `uv remove`, never by hand. Dev-only tools go in groups: `uv add --dev <tool>` or `uv add --group <name> <tool>`.
- Run everything with `uv run`; use `uvx` for one-off tools that aren't dependencies. Don't add venv activation steps (`source .venv/bin/activate`) to tasks or docs.
- `uv.lock` is committed. CI sets `UV_LOCKED=1`, so a stale lock fails the build: run `uv lock` and commit.
- The Python version is pinned in `mise.toml` only, and `requires-python` in `pyproject.toml` agrees with it. There is no `.python-version`.
- (tool) This project uses Python as a tool, not a package: `pyproject.toml` only defines and locks the environment, with `[tool.uv] package = false`. Don't add `[build-system]`, a `src/` layout or entry points.
- (package) This project is an installable package: code lives in `src/<name>/`, and `[build-system]` builds it.
<!-- section ends -->
