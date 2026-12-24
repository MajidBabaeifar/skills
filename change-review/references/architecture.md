# Architecture

**Binding decisions first**, when the change chooses a technology, protocol, boundary or cross-team
convention. Read the ADRs kept in the repository (`docs/adr/`, `docs/decisions/`): one that is accepted
on the default branch is binding.
Then check organisation-wide ADRs, if you can reach them.
A change that contradicts an accepted ADR is Major, or a Blocker when its consequence meets that row. If
you could not reach the ADRs, write that under Coverage; it is not the same as "no ADR applies".

- **Fit:** how does the repository already solve this? A second way needs a reason in the MR.
- **Boundaries:** does a layer reach past its neighbour, or does domain logic land in a controller, view
  or pipeline? Is there a new import cycle?
- **Contracts:** API, GraphQL schema, event, database, config. Can old and new versions run together
  during the rollout? Removing, renaming or tightening something breaks existing consumers; find them.
- **Data:** is the migration reversible, safe on a large table (a lock held for a rewrite, an index build
  or a backfill), and safe with the old code still running (a rename, a drop or a new required column in
  one step is not)? Does it edit a migration already on the default branch, which has probably run,
  instead of adding a new one? Do the schema and the model or entity change together?
- **Dependencies:** what does a new one replace, is it maintained, is its licence allowed, and would a few
  lines do instead?
- **Failure:** what happens to this service when the new thing it calls is slow or down?
- **Blast radius:** count the callers of what changed. The more there are, the stronger the evidence of
  compatibility must be.

Suggest a different design only when the current one has a concrete cost. For a decision that is expensive
to undo and recorded nowhere, recommend an ADR instead of arguing it in the review.
