# Adopt a slim subset of Matt Pocock's skills, for Claude Code and Copilot only

This repo started from [mattpocock/skills](https://github.com/mattpocock/skills) (v1.3.2). It took `setup-matt-pocock-skills`, `grill-me`, `grill-with-docs`, `to-spec`, `to-tickets` and `implement`, plus their dependencies `grilling`, `domain-modeling`, `tdd` and `code-review`, and added a personal `implement-spec-phased`. The upstream repo serves many harnesses and many workflows. That made the skills carry indirection that a single user on two harnesses with one workflow doesn't need, so most of it was cut.

## What upstream looks like, and what we did with it

- **Bucketed `skills/` + explicit `skills` array in `plugin.json`**, so the plugin ships only the "promoted" buckets. Here there is one flat `skills/` and every skill ships, so the array is gone.
- **Per-skill `agents/openai.yaml`, Codex/Gemini/skills.sh install routes, a canonical install block**. Dropped: Claude Code and Copilot both read `.claude-plugin/`.
- **Listed in `claude-plugins-official`, plus a self-marketplace fallback**. Here: the self-marketplace only, so the plugin installs on any account (such as a client workspace) without a public listing. `plugin.json` has no `version`, so each commit is an update. (Superseded by [ADR 0002](./0002-version-with-release-please.md).)
- **Per-skill aihero docs pages, a router skill (`ask-matt`), changesets, npm release tooling, issue templates, triage workflows, `.out-of-scope/`**. Dropped. The README plus short `docs/workflow.md` and `docs/skills/<name>.md` pages replace the docs site and router.
- **A pluggable issue tracker (GitHub, GitLab, local markdown, other) with a triage-label mapping and wayfinder operations, configured into `docs/agents/*.md` by the setup skill**. Replaced by one fixed local convention, `.scratch/<cycle>/{spec.md,tickets/,build.md,review.md}`, written straight into the skills. The setup skill then only has to write the workflow guide and ignore `.scratch/`. Ticket state is a fixed `Status:` vocabulary (`ready-for-agent`, `ready-for-human`, `resolved`).
- **Root `GLOSSARY.md` / `GLOSSARY-MAP.md`, multi-context support**. Replaced by `docs/glossary.md` and `docs/adr/`: only `README.md` lives at a target repo's root. (`docs/adr/` superseded by per-area design docs: [ADR 0003](./0003-design-docs-instead-of-adrs.md).)
- **`grilling` and `domain-modeling` as shared model-invoked skills behind thin `grill-me` / `grill-with-docs` wrappers**. Inlined into the two user-invoked skills.
- **`code-review`**. Renamed to `agent-code-review`, because Claude Code and Copilot CLI both ship a built-in `code-review` that a bare name would hit. (An interim name, `spec-review`, undersold the Standards axis.)
- **One setup skill that picks between `CLAUDE.md` and `AGENTS.md`**. Split in two, both prefixed `jb-skills-` because "setup" alone is too generic to share a namespace with other plugins: `jb-skills-setup-claude` writes `CLAUDE.local.md` (local, never committed), and `jb-skills-setup-copilot` writes `.github/instructions/jb-skills.instructions.md`. Copilot reads neither `CLAUDE.local.md` nor, in VS Code, `CLAUDE.md`.
- **Complexity tiers lived in `implement-spec-phased`'s triage step**. They moved into `to-tickets`, so every ticket carries a tier and suggested model whichever implement skill runs it.

## Considered options

- **Depend on the upstream plugin for `tdd` / `code-review` instead of bundling them.** Rejected: a client machine would need two plugins, and bare skill names collide.
- **No marketplace file, install only by cloning into `~/.claude/skills/`.** Rejected as the main route in favour of `claude plugin install`, which can auto-update. Cloning (and `copilot plugin install JoshuaBotha/jb-skills`) stays documented in the README for machines that block extra marketplaces.
