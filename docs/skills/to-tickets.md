# to-tickets

**Type:** user-invoked, `/to-tickets [cycle-slug or spec path]`. **Workflow role:** step 3 (tickets). **Source:** [SKILL.md](../../skills/to-tickets/SKILL.md), [TIERS.md](../../skills/to-tickets/TIERS.md).

## What it does

Breaks a spec into **tickets**: thin vertical slices, each a file in `.scratch/<cycle-slug>/tickets/`, each declaring which tickets block it and a **tier** that sets the effort to build it with.

## When to use it

After `/to-spec`. It also works from a plan in the conversation when there's no spec.

## Reads and writes

| Reads | Writes |
|---|---|
| `.scratch/<cycle-slug>/spec.md`, the code, `docs/glossary.md`, the design docs of the areas it touches | `.scratch/<cycle-slug>/tickets/NN-<slug>.md`, one per ticket, numbered from `01` in dependency order |

## How it works

1. **Gather context** from the spec, and **explore** the code it touches, looking for prefactoring that makes the change easy. A ticket that must follow a design decision cites it by number.
2. **Draft tracer-bullet slices.** Each cuts a narrow but complete path through every layer (schema, API, UI, tests), is verifiable on its own, and fits one fresh context window. Prefactoring comes first.
3. **Wide refactors** (one mechanical change with a huge blast radius) are the exception. They become expand, migrate in batches, contract, so CI stays green between tickets.
4. **Mark each ticket** `ready-for-agent` or `ready-for-human`, and give each agent ticket a **tier**:

   | Tier | Typical signals | Effort |
   |---|---|---|
   | S | docs/config only, one module, follows an existing pattern, 3 or fewer acceptance criteria | low |
   | M | 2 to 4 modules, extends existing seams | medium |
   | L | new abstraction or seam, library internals, concurrency or resumable state, new test harness, 4+ tickets depend on it | high |

   The strongest signal present sets the tier, and the reason is written next to it. Tickets name no model: the implement skills map a tier to one per harness (in Claude Code, `sonnet` for S and M and `opus` for L; in Copilot, the session's model, such as Copilot Fusion). That keeps a Copilot run from being steered onto Claude models because a ticket said `sonnet`.
5. **Quiz you** on granularity, blocking edges and tiers, and iterate until you approve.
6. **Write the files** and point at `/implement` or `/implement-spec-phased`.

## Ticket shape

```markdown
# 03: <title>

**Status:** ready-for-agent
**Blocked by:** 01
**Tier:** M (medium): extends the envelope seam
**Spec:** `.scratch/<slug>/spec.md` user stories 4-7

## What to build
## Acceptance criteria
```

## Origin

Adapted from [`to-tickets`](https://github.com/mattpocock/skills/tree/v1.3.2/skills/engineering/to-tickets) in [mattpocock/skills](https://github.com/mattpocock/skills) v1.3.2, used under the MIT License (see [THIRD_PARTY_NOTICES.md](../../THIRD_PARTY_NOTICES.md)).

Upstream published to a configured tracker (local files or GitHub/GitLab issues with native blocking links and labels). Here it is local files only. Tiers are new: they came from the triage step of the personal `implement-spec-phased` and moved here, so every ticket carries its tier whichever implement skill builds it. Tiers first named Claude models (`sonnet`, `opus`); they now name only an effort, and the model is chosen per harness (see [ADR 0004](../../.agents/adr/0004-model-neutral-tiers.md)).
