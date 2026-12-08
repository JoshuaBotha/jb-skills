# Phases

Each agent ticket's tier comes from its `**Tier:**` line (written by `/to-tickets`); a missing tier defaults to M. `ready-for-human` tickets get no tier and stay in the log only as blockers.

Group the agent tickets into phases of at most N (the phase size):

1. Topologically sort the agent tickets by their blocking relationships; break ties by ticket number.
2. Fill each phase in that order. A ticket may sit in the same phase as a ticket it depends on; it waits for that merge inside the phase.
3. A ticket blocked by an unresolved human ticket goes no earlier than the phase after the one in which that human ticket is expected to be done. Flag it at the approval gate.
4. The review (`agent-code-review` plus fixes) is always its own final phase.

Done when every agent ticket is in exactly one phase and no ticket sits in an earlier phase than any ticket it depends on.
