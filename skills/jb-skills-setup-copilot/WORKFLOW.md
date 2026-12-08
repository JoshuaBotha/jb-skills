## jb-skills workflow

This repo uses the jb-skills plugin. Work moves through one **cycle** per feature or change:

```
/grill-me or /grill-with-docs  ->  /to-spec  ->  /to-tickets  ->  /implement or /implement-spec-phased
```

| Step | Skill | Use it when |
|---|---|---|
| 1. Grill | `/grill-me` | You have a plan or idea to stress-test, and the domain language is already clear. |
| | `/grill-with-docs` | Same, but the discussion should also sharpen terms in `docs/glossary.md` and record hard-to-reverse decisions in `docs/adr/`. |
| 2. Spec | `/to-spec` | The grilling reached a shared understanding. It synthesises the conversation into `spec.md` without interviewing again. |
| 3. Tickets | `/to-tickets` | A spec exists. It splits it into vertical-slice tickets with blocking edges and a complexity tier (and suggested model) per ticket. |
| 4. Implement | `/implement` | The tickets fit in one session. Works the tickets in order with TDD, then reviews against the spec. |
| | `/implement-spec-phased` | The work is large. Builds in resumable phases of N tickets with one subagent per ticket at its tier's model, merging to an integration branch. |

Supporting skills, loaded by the model when needed: `tdd` (red-green loop at agreed seams) and `agent-code-review` (reviews a diff against the spec and the repo's standards).

### Where things live

```
README.md                 the only doc at the repo root (besides agent instruction files)
docs/                     every other doc
  glossary.md             domain terms (created when the first term is resolved)
  adr/NNNN-<slug>.md      decisions that are hard to reverse, surprising, and a real trade-off
.scratch/                 git-ignored working area
  <cycle-slug>/           one folder per grill-to-implement cycle
    spec.md               from /to-spec
    tickets/NN-<slug>.md  from /to-tickets, one file per ticket, numbered from 01 in dependency order
    build.md              /implement-spec-phased build log
    review.md             agent-code-review report
```

Put new documentation under `docs/` (in the topic file it belongs to, or a new file), never at the root.

### Ticket fields

Each ticket file opens with:

- `**Status:**` `ready-for-agent` (an agent can build it), `ready-for-human` (needs a person), or `resolved`.
- `**Blocked by:**` the ticket numbers that must be resolved first, or `None`.
- `**Tier:**` `S` (sonnet / low), `M` (sonnet / medium) or `L` (opus / high), with a few words naming the signal that set it. The tier is the suggested model and effort for whoever implements the ticket.
