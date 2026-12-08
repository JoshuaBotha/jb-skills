# Templates

Starting points for the files `jb-skills-init-repo` generates. `<...>` is a value to fill in. Adapt them to the repo: when a file already exists, keep what it does and change only what the conventions require.

## mise.toml

```toml
# Tool versions for <project>. Tasks are bash files in .mise/tasks/ (path = task name).
#   mise install       install the tools below
#   mise run setup     install dependencies
#   mise tasks         list tasks

[tools]
python = "<X.Y>"   # keep requires-python in pyproject.toml in step
uv = "<X.Y>"

[env]
# Make uv use mise's Python instead of downloading its own.
UV_PYTHON = { value = "{{ tools.python.path }}", tools = true }
```

- Fill versions with `mise latest <tool>`, to minor precision, unless something else constrains them (a Lambda runtime, a Docker base image): then pin to that and say why in a trailing comment.
- Add the repo's other tools the same way (`node`, `terraform`, `go`, ...). Mark a heavy tool that only some tasks need as lazy (`java = { version = "<v>", lazy = true }`) and say which task needs it.
- Leave out `python`, `uv` and the `[env]` line if the repo has no Python.

## pyproject.toml (Python)

**Tool** (the default): run `uv init --bare --name <name>`, then make it match:

```toml
[project]
name = "<name>"
version = "0.1.0"
requires-python = ">=<X.Y>,<<X.Y+1>"
dependencies = []

[tool.uv]
package = false
```

**Package**: run `uv init --package --name <name>` (or `--lib` for a library with no CLI), then set `requires-python = ">=<X.Y>"`.

Either way: delete `.python-version` if uv created one, then add dev tools with `uv add --dev ruff pytest ty` (or the set the user chose), and run `uv lock`.

## Tasks (.mise/tasks/)

Every file is executable (`chmod +x`) and has no extension. These are the Python versions; for another stack, keep the names and swap the commands (`npm ci` / `npm test`, `terraform fmt -check`, ...).

`.mise/tasks/setup`:

```bash
#!/usr/bin/env bash
#MISE description="Install dependencies into .venv"
set -euo pipefail
cd "$MISE_PROJECT_ROOT"

uv sync
```

`.mise/tasks/lint/_default` (`lint`):

```bash
#!/usr/bin/env bash
#MISE description="Lint and check formatting with ruff, changing nothing"
set -euo pipefail
cd "$MISE_PROJECT_ROOT"

uv run ruff check .
uv run ruff format --check .
```

`.mise/tasks/lint/fix` (`lint:fix`):

```bash
#!/usr/bin/env bash
#MISE description="Apply ruff fixes and formatting"
set -euo pipefail
cd "$MISE_PROJECT_ROOT"

uv run ruff check --fix .
uv run ruff format .
```

If the user chose not to enforce formatting, drop both `ruff format` lines and say so in the descriptions ("the code is not ruff-formatted; don't run ruff format").

`.mise/tasks/typecheck` (only if a type checker was chosen):

```bash
#!/usr/bin/env bash
#MISE description="Type check with ty"
set -euo pipefail
cd "$MISE_PROJECT_ROOT"

uv run ty check
```

`.mise/tasks/test/_default` (`test`; a folder, so `test:unit` and the like can sit beside it later):

```bash
#!/usr/bin/env bash
#MISE description="Run the tests. Extra args go to pytest"
set -euo pipefail
cd "$MISE_PROJECT_ROOT"

uv run pytest "$@"
```

`.mise/tasks/check`:

```bash
#!/usr/bin/env bash
#MISE description="Everything CI runs: lint, type check and tests"
#MISE depends=["lint", "typecheck", "test"]
set -euo pipefail
```

Drop `typecheck` from `depends` if there is no such task.

## .github/workflows/ci.yml

```yaml
# Every step that builds or tests is a mise task, so `mise run check` reproduces CI locally.
name: CI

on:
  pull_request:
  push:
    branches: [<default-branch>]
  workflow_dispatch:

permissions:
  contents: read

concurrency:
  group: ${{ github.workflow }}-${{ github.ref }}
  cancel-in-progress: ${{ github.event_name == 'pull_request' }}

env:
  # uv fails on a stale uv.lock instead of rewriting it.
  UV_LOCKED: "1"
  FORCE_COLOR: "1"

jobs:
  check:
    name: Check
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      # GitHub-native: checkout and tool install can't be mise tasks.
      - uses: actions/checkout@<sha> # <tag>
      - uses: jdx/mise-action@<sha> # <tag>
      - run: mise run setup
      - run: mise run check
```

- Drop `UV_LOCKED` for a repo with no Python.
- Pin each action to the commit SHA of its latest release, with the tag in the comment:
  ```sh
  tag=$(gh api repos/<owner>/<repo>/releases/latest --jq .tag_name)
  gh api repos/<owner>/<repo>/commits/"$tag" --jq .sha
  ```
  If `gh` isn't available or not signed in, pin to the major tag (`@v5`) instead and tell the user.
- If the repo has lazy tools that CI needs, pass `install_args: --include-lazy` to `jdx/mise-action` with a comment saying which task needs them.

## .github/dependabot.yml

Keeps the SHA pins current:

```yaml
version: 2
updates:
  - package-ecosystem: github-actions
    directory: /
    schedule:
      interval: weekly
```

If the file already exists, add the `github-actions` entry and leave the others alone.
