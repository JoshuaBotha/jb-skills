---
name: jb-skills-init-repo
description: "Set up or align a repo's tooling: mise for tool versions and file tasks, uv for Python, CI that runs mise tasks, and a Repo conventions section in the agent instructions file."
disable-model-invocation: true
---

# Init repo

Scaffold the tooling conventions into the current repo, or bring an existing repo in line with them. The conventions themselves are in [CONVENTIONS.md](CONVENTIONS.md); the files to generate are in [TEMPLATES.md](TEMPLATES.md).

It is prompt-driven, not a script: explore, present a plan, confirm, then write. Re-running it updates what it wrote before instead of duplicating it. It never commits.

## 1. Explore

Read what exists; don't assume:

- Is this a git repo (`git rev-parse --show-toplevel`)? Work from its root. Note the default branch.
- **Is it worth it?** These conventions are for projects that will be maintained, shared or run in CI. A scratch folder, spike or one-off script doesn't need them: if the repo looks like one, say so in step 2 and recommend stopping. For a lone Python script, recommend PEP 723 inline metadata (`uv add --script <file> <dep>`) instead.
- **Stack**: `pyproject.toml`, `uv.lock`, `package.json`, `go.mod`, `*.tf`, `Dockerfile`, and so on. Python gets the full treatment below; for other stacks, pin the tools in `mise.toml` and wrap the project's existing commands in tasks.
- **Python kind**: is it a package meant to be imported or distributed (has `[build-system]`, a `src/<name>/` layout, publish workflows), or Python used as a tool (scripts, jobs, Lambda handlers, notebooks)? Default to tool unless the evidence says package.
- **mise**: `mise.toml` or `.mise.toml`, inline `[tasks]`, a `mise-tasks/` or `.mise/tasks/` folder, and the pinned tools.
- **Things the conventions replace**: `.python-version`, `.tool-versions`, `.nvmrc`, `requirements*.txt`, `Pipfile`, `poetry.lock`, `setup.py`, a `Makefile` or `scripts/` that duplicates tasks, and manual venv activation in docs or direnv files (`source .venv/bin/activate`, `_.python.venv`).
- **CI**: `.github/workflows/*.yml`. Do steps run commands directly instead of `mise run`? Are actions pinned?
- **Linting**: `.pre-commit-config.yaml`, ruff, mypy or ty settings in `pyproject.toml`. Is the code ruff-formatted already (`uv run ruff format --check .` or `uvx ruff format --check .`)?
- **Agent instructions**: `CLAUDE.md`, `AGENTS.md`, `CLAUDE.local.md`. Is one a symlink to, or an `@`-import of, another? Does one already have a `## Repo conventions` section?

Done when you can say, for each of the files in [TEMPLATES.md](TEMPLATES.md), whether it is missing, present and aligned, or present and different.

## 2. Present and ask

Summarise the stack, what's already aligned, what's missing, and what differs. Then ask, leading each with the recommended answer. Skip any question whose answer exploration already settled.

1. **Scope.** Which parts to do: mise and tasks, Python (uv), CI, Dependabot for action pins, the conventions section. Recommend all that apply to the stack.
2. **Python kind**, if Python: tool (recommended unless step 1 found package evidence) or package.
3. **Dev tools**, if Python: ruff for lint and format, pytest, and ty for type checks (recommended set), or the user's edit of it. If the code isn't ruff-formatted, recommend leaving format out of `lint` rather than reformatting the code base.
4. **Migrations**, one line each, only for things step 1 found: for example `.mise.toml` -> `mise.toml`, `mise-tasks/` -> `.mise/tasks/`, inline `[tasks]` -> files, `requirements.txt` -> `uv add`, `.python-version` -> `mise.toml`, CI steps -> `mise run`. Recommend each, but let the user drop any.
5. **Where the conventions section goes**:
   - `CLAUDE.md` (recommended for a repo you own: collaborators and their agents read it).
   - `AGENTS.md`, if the repo already uses it or the user also works in Copilot here. Then make sure Claude Code reads it too: either `CLAUDE.md` is a symlink to `AGENTS.md` (or the reverse), or `CLAUDE.md` contains an `@AGENTS.md` import. If one file is a symlink, write to its target.
   - `CLAUDE.local.md`, if nothing about agents should be committed (a client's repo). Note that the scaffolded files themselves still need committing to be useful.

## 3. Confirm

Show the user the plan: each file to create, change, move or delete, and the `## Repo conventions` section you will write (from [CONVENTIONS.md](CONVENTIONS.md), trimmed to what applies). Let them edit before writing.

## 4. Write

Follow [TEMPLATES.md](TEMPLATES.md). In order:

1. **Migrations** the user accepted. Move with `git mv` so history follows. Before deleting a file such as `requirements.txt`, carry its contents over (`uv add -r requirements.txt`) and show the user what was added.
2. **`mise.toml`**: pin each tool to the latest version (`mise latest <tool>`, to minor precision), unless the repo already pins one or something else constrains it (a Lambda runtime, a Docker base image). Keep existing pins and comments. Then run `mise install`.
3. **Python**: create or align `pyproject.toml` for the chosen kind, add dev tools with `uv add --dev`, and run `uv lock`. Never hand-edit dependency lists.
4. **Tasks** in `.mise/tasks/`, then `chmod +x` each one. Keep any task the repo already has that does real work; align its header, don't replace it.
5. **CI** workflow and, if chosen, `.github/dependabot.yml`. In an existing workflow, replace direct commands with `mise run <task>` (creating the task if needed) and leave the rest of the workflow alone.
6. **Conventions section** in the chosen file. Create the file if needed. If the section exists, replace that section only and leave the rest of the file alone. Add a short **Commands** list after it, naming the tasks that now exist.
7. **`.gitignore`**: make sure `.venv/` is ignored for Python.

## 5. Verify

Run, and fix what fails:

- `mise tasks`: every task is listed with its description.
- `mise run check`.
- For Python: `uv lock --check`.

A fresh repo with no tests yet fails `pytest` with exit code 5 (no tests collected). Don't hide that by adding a placeholder test or masking the exit code: report it, so the first real test fixes it.

Done when `mise run check` passes, or its only failure is "no tests collected" and you've told the user.

## 6. Report and hand over

Tell the user what was created, changed, moved and deleted, and anything you left alone on purpose. Nothing is committed: suggest they review `git status` and commit.

Then ask whether they also want the jb-skills workflow in this repo (the grill, spec, tickets, implement cycle). Those setup skills are user-invoked, so you can't run them: if the user says yes, tell them to type `/jb-skills-setup-claude` for Claude Code, `/jb-skills-setup-copilot` for Copilot, or both if they use both.
