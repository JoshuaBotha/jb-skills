# Tiers

Every `ready-for-agent` ticket gets a **tier**. The tier says how hard the ticket is and how much effort whoever implements it should spend: an implementer subagent in `/implement-spec-phased`, or the session running `/implement`. `ready-for-human` tickets get no tier.

A tier names no model. The harness that builds the ticket maps the tier to a model (see below), so the same tickets work in Claude Code and in Copilot.

Score each ticket by reading the ticket itself and the code it will touch. The **strongest signal present** sets the tier:

| Tier | Signals | Effort |
|---|---|---|
| S | Docs or config only; one module; follows a pattern already in the code; 3 or fewer acceptance criteria | `low` |
| M | 2 to 4 modules; extends existing seams; tests run locally without a new harness | `medium` |
| L | New abstraction or seam; relies on library internals or pinned-version behaviour; concurrency, resumable state or cross-dialect logic; new test harness or external systems; 4 or more tickets downstream depend on it | `high` |

Give each ticket a reason of a few words naming the signal that set its tier, so the user can check the call. Write it on the ticket as:

```
**Tier:** M (medium): extends the envelope seam
```

Never write a model name on a ticket.

## Models per harness

The implement skills apply this mapping when they build. It's here so the quiz can explain it.

| Harness | S | M | L |
|---|---|---|---|
| Claude Code | `sonnet` | `sonnet` | `opus` |
| GitHub Copilot, or any other | the session's model | the session's model | the session's model |

In Copilot the implementer never picks a model by name, not even a Claude model that Copilot offers: subagents run at whatever model the user chose for the session. The user can name a model per ticket at the `/implement-spec-phased` approval gate.

**Copilot Fusion.** To run on Fusion, pick **Copilot Fusion** in the model picker and choose an effort level: Fusion Standard suits cycles of S and M tickets, Fusion High or Max suits cycles with L tickets. Fusion has no documented model identifier for subagents, so subagents aren't pinned to it; whether they inherit it from the session isn't documented either.
