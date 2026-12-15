## jb-skills workflow

This repo uses the jb-skills plugin. Work moves through one **cycle** per feature or change:

```
/grill-me or /grill-with-docs  ->  /to-spec  ->  /to-tickets  ->  /implement or /implement-spec-phased
```

| Step | Skill | Use it when |
|---|---|---|
| 1. Grill | `/grill-me` | You have a plan or idea to stress-test, and the domain language is already clear. |
| | `/grill-with-docs` | Same, but the discussion should also sharpen terms in `docs/glossary.md` and record hard-to-reverse decisions in the area's design doc, `docs/<area>/design.md`. |
| 2. Spec | `/to-spec` | The grilling reached a shared understanding. It synthesises the conversation into `spec.md` without interviewing again. |
| 3. Tickets | `/to-tickets` | A spec exists. It splits it into vertical-slice tickets with blocking edges and a complexity tier (S, M or L) per ticket. |
| 4. Implement | `/implement` | The tickets fit in one session. Works the tickets in order with TDD, then reviews against the spec. |
| | `/implement-spec-phased` | The work is large. Builds in resumable phases of N tickets with one subagent per ticket at its tier's effort, merging to an integration branch. |

Supporting skills, loaded by the model when needed: `tdd` (red-green loop at agreed seams) and `agent-code-review` (reviews a diff against the spec and the repo's standards).

### Where things live

```
README.md                 the only doc at the repo root (besides agent instruction files)
docs/                     every other doc
  glossary.md             domain terms (created when the first term is resolved)
  <area>/design.md        decisions for one area (package, component or subsystem), numbered with
                          an area prefix (S1, S2, ...), each with the options considered and its evidence
  design.md               the same, in a repo with only one area
  <area>/<topic>.md       operator docs: only what the code accepts; the why stays in design.md
.scratch/                 git-ignored working area
  <cycle-slug>/           one folder per grill-to-implement cycle
    spec.md               from /to-spec
    tickets/NN-<slug>.md  from /to-tickets, one file per ticket, numbered from 01 in dependency order
    build.md              /implement-spec-phased build log
    review.md             agent-code-review report
```

Put new documentation under `docs/` (in the topic file it belongs to, or a new file), never at the root.

Before working in an area, read `docs/glossary.md` and that area's design doc. Cite decisions by doc and number (`docs/silver/design.md S4`). When the code moves on, revise the decision in place (what changed, when and why, keeping the dropped option under *Considered*) in the same change as the code.

### Ticket fields

Each ticket file opens with:

- `**Status:**` `ready-for-agent` (an agent can build it), `ready-for-human` (needs a person), or `resolved`.
- `**Blocked by:**` the ticket numbers that must be resolved first, or `None`.
- `**Tier:**` `S` (low), `M` (medium) or `L` (high), with a few words naming the signal that set it. The tier sets the effort for whoever implements the ticket and names no model. Claude Code maps S and M to `sonnet` and L to `opus`. In Copilot, subagents run at the session's model; to use Copilot Fusion, pick it in the model picker (Standard for S and M work, High or Max for L).

### Repo overrides

Repo-specific changes to the workflow above. They win over it, and re-running setup keeps them.

- None.
