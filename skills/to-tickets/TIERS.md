# Tiers

Every `ready-for-agent` ticket gets a **tier**. The tier is the suggested model and effort for whoever implements it: an implementer subagent in `/implement-spec-phased`, or a hint for which model to run `/implement` on. `ready-for-human` tickets get no tier.

Score each ticket by reading the ticket itself and the code it will touch. The **strongest signal present** sets the tier:

| Tier | Signals | Model / effort |
|---|---|---|
| S | Docs or config only; one module; follows a pattern already in the code; 3 or fewer acceptance criteria | `sonnet` / `low` |
| M | 2 to 4 modules; extends existing seams; tests run locally without a new harness | `sonnet` / `medium` |
| L | New abstraction or seam; relies on library internals or pinned-version behaviour; concurrency, resumable state or cross-dialect logic; new test harness or external systems; 4 or more tickets downstream depend on it | `opus` / `high` |

Give each ticket a reason of a few words naming the signal that set its tier, so the user can check the call. Write it on the ticket as:

```
**Tier:** M (sonnet / medium): extends the envelope seam
```

The model names are Claude Code's. In a harness without them, pick the nearest equivalent: a fast model for S and M, the strongest available for L.
