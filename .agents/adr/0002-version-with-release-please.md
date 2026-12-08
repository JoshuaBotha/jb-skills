# Version the plugin with release-please

[ADR 0001](./0001-adopt-slim-matt-pocock-skills.md) left `version` out of `plugin.json`, so every pushed commit was an update for installed users. `claude plugin validate` warns about that, and the model has two costs: users have no changelog to see what changed, and a half-finished commit on `main` ships the moment it's pushed.

## Decision

`plugin.json` carries a semver `version`, starting at `0.1.0`, and release-please owns it:

- Commits on `main` follow Conventional Commits.
- `.github/workflows/release.yml` runs release-please on each push to `main`. It keeps a release PR open that bumps `plugin.json` (through `extra-files` in `release-please-config.json`) and `.release-please-manifest.json`, and adds to `CHANGELOG.md`.
- Merging the release PR tags the release. That's when installed users get the update.
- `marketplace.json` has no version of its own, so there is one source of truth.
- Before 1.0.0, `bump-minor-pre-major` keeps a breaking change at a minor bump.

## Consequences

- Pushing to `main` no longer ships; merging the release PR does. Several commits can go out as one release.
- Commit messages matter. A non-conventional message still lands, but it doesn't trigger or appear in a release.
- The repo needs Actions allowed to create pull requests (Settings > Actions > General).
- Users who cloned the repo into `~/.claude/skills/` or installed from a local path still get changes on `git pull`, versioned or not.

## Considered options

- **Keep no version.** Rejected: the validator warns, and there is no changelog.
- **Bump the version by hand.** Rejected: easy to forget, and a forgotten bump means users silently miss changes.
