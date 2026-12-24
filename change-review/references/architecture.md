# Architecture

**Binding decisions first.** Find the ADRs or design docs that apply, if there are any. A
change that contradicts an accepted ADR is at least Major. If you could not reach the ADRs, write that
under Coverage; it is not the same as "no ADR applies".

- **Fit:** how does the repository already solve this? A second way needs a reason in the MR.
- **Boundaries:** does a layer reach past its neighbour, or does domain logic land in a controller, view
  or pipeline? Is there a new import cycle?
- **Contracts:** API, GraphQL schema, event, database, config. Can old and new versions run together
  during the rollout? Removing, renaming or tightening something breaks existing consumers; find them.
- **Data:** is the migration reversible, safe on a large table, and safe with the old code still running?
- **Dependencies:** what does a new one replace, is it maintained, is its licence allowed, and would a few
  lines do instead?
- **Failure:** what happens to this service when the new thing it calls is slow or down?
- **Blast radius:** count the callers of what changed. The more there are, the stronger the evidence of
  compatibility must be.

Suggest a different design only when the current one has a concrete cost. For a decision that is expensive
to undo and recorded nowhere, recommend an ADR instead of arguing it in the review.
