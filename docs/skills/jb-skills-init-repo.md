# jb-skills-init-repo

**Type:** user-invoked, `/jb-skills-init-repo`. **Workflow role:** none; run once per repo, usually before the setup skills. **Source:** [SKILL.md](../../skills/jb-skills-init-repo/SKILL.md), [CONVENTIONS.md](../../skills/jb-skills-init-repo/CONVENTIONS.md), [TEMPLATES.md](../../skills/jb-skills-init-repo/TEMPLATES.md).

## What it does

Sets up a repo's tooling, or brings an existing repo in line:

- `mise.toml` pins the tool versions.
- Tasks are bash files in `.mise/tasks/`.
- Python is managed with uv. A project that uses Python as a tool gets `package = false`, unless it really is a package.
- A CI workflow runs `mise run check`, with actions pinned to commit SHAs and Dependabot keeping the pins current.

It then writes a `## Repo conventions` section into the repo's agent instructions file, so every agent working in the repo follows the same rules, not only the one with your global preferences loaded.

## When to use it

- When starting a repo that will be maintained, shared or run in CI.
- On an older repo whose tooling has drifted, for example a `.mise.toml`, a `mise-tasks/` folder, inline `[tasks]`, `requirements.txt`, `.python-version`, or CI steps that run commands directly. It proposes each migration, and you choose which ones to apply.
- Again after the conventions change, to refresh the section. It replaces only its own section.

Not for scratch folders or one-off scripts. The skill says so and recommends PEP 723 inline metadata for a lone script.

## Reads and writes

| Reads | Writes |
|---|---|
| `mise.toml` / `.mise.toml`, task folders, `pyproject.toml`, `uv.lock`, legacy Python files (`requirements*.txt`, `Pipfile`, `poetry.lock`, `.python-version`), `.github/workflows/`, `.pre-commit-config.yaml`, `CLAUDE.md`, `AGENTS.md`, `CLAUDE.local.md` | `mise.toml`, `.mise/tasks/*`, `pyproject.toml` and `uv.lock`, `.github/workflows/ci.yml`, `.github/dependabot.yml`, `.gitignore`, the `## Repo conventions` section; moves or removes the legacy files you agree to migrate |

## How it works

1. **Explore.** It works out the stack, whether Python is a tool or a package, and, for each file it would generate, whether that file is missing, aligned or different.
2. **Ask** about scope, dev tools (ruff, pytest and ty by default), each migration, and where the section goes. The choices are `CLAUDE.md`, `AGENTS.md` (kept readable by Claude Code through a symlink or an `@` import), or `CLAUDE.local.md` for a client's repo.
3. **Confirm** the full plan and the section text before writing.
4. **Write.** It applies migrations with `git mv`, pins tools with `mise latest`, and changes dependencies through `uv add`. In existing workflows and tasks it changes only what the conventions require and keeps the rest.
5. **Verify** with `mise tasks`, `mise run check` and `uv lock --check`. On a repo with no tests yet, pytest reports "no tests collected". The skill reports this rather than hiding it.
6. **Hand over.** Nothing is committed. It asks whether you also want the jb-skills workflow. The setup skills are user-invoked, so it tells you to run `/jb-skills-setup-claude` or `/jb-skills-setup-copilot` and can't run them for you.

The section in [CONVENTIONS.md](../../skills/jb-skills-init-repo/CONVENTIONS.md) is deliberately generic. Facts about one project, such as what a task does or why a tool is pinned, belong in the **Commands** list the skill writes after the section, or in the rest of the file.

## Origin

New in jb-skills, with no upstream text. Its explore, ask, confirm, write shape follows the setup skills, which were adapted from [`setup-matt-pocock-skills`](https://github.com/mattpocock/skills/tree/v1.3.2/skills/engineering/setup-matt-pocock-skills) in [mattpocock/skills](https://github.com/mattpocock/skills) (see [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)). The conventions are distilled from the maintainer's global agent preferences (mise, uv, CI) and from their recent repos. From those repos it takes the practices the global preferences don't spell out: SHA-pinned actions with Dependabot, `UV_LOCKED=1` in CI, `cd "$MISE_PROJECT_ROOT"` in every task, and `_default` task files.
