# jb-skills

A personal agent-skills plugin for **Claude Code and GitHub Copilot only**. Other harnesses (Codex, Gemini, skills.sh) are out of scope: don't add their metadata files (`agents/openai.yaml`, `.codex-plugin/`, etc.).

## Layout

- `skills/<name>/SKILL.md`: one flat folder per skill, plus any reference files that skill alone uses. Claude Code and Copilot auto-discover `skills/`, so `.claude-plugin/plugin.json` carries no `skills` array.
- `docs/workflow.md`: the end-to-end cycle (grill, spec, tickets, implement) for a human reader.
- `docs/skills/<name>.md`: one human-facing page per skill: what it does, when to use it, what it reads and writes, how it works, and where it came from.
- `README.md`: the skill tables (each name links to its docs page), install commands (marketplace and without), and dev commands.
- `.claude-plugin/plugin.json`: plugin manifest. Its `version` is owned by release-please: never edit it by hand. Installed users get an update only when a release bumps it.
- `.claude-plugin/marketplace.json`: makes this repo its own single-plugin marketplace, so `claude plugin install` and `copilot plugin install` work. It isn't listed in any public marketplace. It carries no version of its own; the plugin's comes from `plugin.json`.
- `.claude-plugin/icon.png`: the plugin icon (1024 px square PNG), referenced from `plugin.json`.
- `release-please-config.json`, `.release-please-manifest.json`, `CHANGELOG.md`, `.github/workflows/release.yml`: releases (see Releases below). `.github/dependabot.yml` keeps the SHA-pinned actions current.
- `.claude/CLAUDE.md`: this file, the maintainer instructions. It lives in `.claude/` because a `CLAUDE.md` at the plugin root triggers a validator warning (plugins don't ship it as context). `AGENTS.md` at the root is a symlink to it, for Copilot.
- `.agents/`: maintainer conventions. `.agents/invocation.md` covers user- vs model-invoked skills and how skills call each other. `.agents/adr/` holds decisions about this repo.

## Adding a skill

1. **Decide the kind** (see `.agents/invocation.md`). It's user-invoked if only you should start it; model-invoked if the agent could usefully reach for it on its own, or another skill needs to call it.
2. **Pick a name**: lowercase, digits and hyphens, at most 64 characters. Check it doesn't collide with a built-in (`code-review`, `review`, `init`, ...) or a skill in a plugin you also install. Setup-style skills that only make sense alongside this plugin start with `jb-skills-`.
3. **Create `skills/<name>/SKILL.md`** with frontmatter:

   ```yaml
   ---
   name: <name>                      # must equal the folder name
   description: <one line>           # user-invoked: human-facing summary; model-invoked: "Use when ..." triggers
   argument-hint: "<args>"           # optional; then read $ARGUMENTS, and fall back to the user's message
   disable-model-invocation: true    # user-invoked only
   ---
   ```

   Write the body as instructions to the agent: numbered steps, each with a "done when" where it helps. Put long reference material in a sibling file in the same folder (for example `TIERS.md`) and link it with a relative path. Never link across skill folders.
4. **Keep it harness-neutral.** Name Claude Code-only tools only as a parenthetical ("in Claude Code: the Skill tool with `jb-skills:tdd`"), and give a Copilot fallback for Claude-only features (per-subagent `model`, `$ARGUMENTS`).
5. **Calling other skills**: only model-invoked ones, by their plugin-qualified name. To depend on a user-invoked skill, tell the human to run it.
6. **Follow the target-repo conventions** if the skill touches them: cycle files in `.scratch/<cycle>/` (`spec.md`, `tickets/NN-<slug>.md`, `build.md`, `review.md`), docs only under `docs/` (`docs/glossary.md`, one design doc per area at `docs/<area>/design.md` or `docs/design.md`, with numbered decisions; format in `skills/grill-with-docs/DESIGN-DOC-FORMAT.md`), ticket `Status` / `Blocked by` / `Tier` lines. If a new skill changes a convention, update every skill, both `WORKFLOW.md` copies, and `docs/workflow.md` together.
7. **Write `docs/skills/<name>.md`** using the same sections as the existing pages: a header line (type, workflow role, source links), What it does, When to use it, Reads and writes (if it touches files), How it works, Origin (if adapted from somewhere). It explains the why and the shape, not a copy of the steps.
8. **Add it to `README.md`**, in the user-invoked or model-invoked table, with the name linking to the docs page. If it's part of the cycle, also add it to both `WORKFLOW.md` copies and `docs/workflow.md`, and to the split table in `.agents/invocation.md`.
9. **Check**: run `mise run check`, then try the skill with `claude --plugin-dir .`.

**Adapting a skill from elsewhere** (such as `mattpocock/skills`): copy it in, then strip ecosystem material: other harnesses' metadata, issue-tracker and label indirection, routers, setup pointers to other plugins, and references to skills that aren't in this repo. Inline a dependency when it's short. Record what changed in the docs page's Origin section, and in an ADR if the decision is significant.

**Attribution** (required for anything copied from elsewhere, so licenses are honoured): only copy from sources whose license allows it, such as MIT. Then:

1. Add a row to `THIRD_PARTY_NOTICES.md` mapping the new file to its source path and tag. For a new source, add a section with its license text exactly as published.
2. Add a `license:` line to the skill's frontmatter naming the license, the source and its copyright holder, and pointing at `THIRD_PARTY_NOTICES.md` (copy the line from an existing adapted skill).
3. Open the docs page's Origin section with a link to the exact upstream source at its tag.
4. Keep the README Credits list current. Never present upstream work as new, and never imply the upstream author endorses this repo.

Skills written from scratch get no `license:` line.

**Changing or renaming a skill**: update its docs page in the same change. A rename touches the folder, the `name:` line, the docs page filename, the README, `.agents/invocation.md`, `WORKFLOW.md`, `docs/workflow.md`, and every plugin-qualified reference (`grep -rn "<old-name>" .`).

## Releases

Commit messages on `main` (or squash-merged PR titles) follow [Conventional Commits](https://www.conventionalcommits.org/): `feat:` for a new or changed skill behaviour, `fix:` for a correction, `docs:`, `ci:`, `chore:` and so on, with `!` or a `BREAKING CHANGE:` footer for a change that breaks how installed users invoke a skill. release-please reads them. PRs are squash-merged with the PR title as the commit message, and `.github/workflows/pr-title.yml` fails a PR whose title isn't conventional (the subject starts lowercase).

On every push to `main`, `.github/workflows/release.yml` runs release-please, which keeps a release PR open. That PR bumps `version` in `.claude-plugin/plugin.json` and `.release-please-manifest.json`, and adds to `CHANGELOG.md`. Merging it tags the release, and installed users then see the update. Before 1.0.0, `feat:` bumps the minor version and a breaking change bumps the minor version too (`bump-minor-pre-major`). `chore:` commits are left out of the changelog.

## Rules

- `skills/jb-skills-setup-claude/WORKFLOW.md` and `skills/jb-skills-setup-copilot/WORKFLOW.md` are the same template and must stay byte-identical.
- No em-dashes in prose. Rewrite with a comma, colon, period or parentheses.
- `mise run check` enforces: the plugin validates; every `name:` equals its folder; the `WORKFLOW.md` copies are identical; every skill has a `docs/skills/<name>.md` page and a README entry; no em-dashes.

## Commands

```sh
mise run validate      # claude plugin validate .
mise run check         # validate + the consistency checks above
claude --plugin-dir .  # try the working copy in a session
```
