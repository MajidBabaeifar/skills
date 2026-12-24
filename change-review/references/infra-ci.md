# Infrastructure and CI

Read the shared pipeline templates the repository includes, if you can reach them. Shared
templates often already provide what looks missing, and behaviour depends on the pinned template version.

**Pipeline**
- Do the rules run the job when intended: MR, default branch, tag, schedule? Can a required job now be
  skipped, or fail without anyone noticing (`allow_failure`, `|| true`, a pipe without `pipefail`)?
- Are images, templates and actions pinned to a version or digest?
- Are secrets masked, protected, and kept from pipelines that untrusted branches can start?
- Is each token or service account limited to what the job needs?

**Images:** small trusted base, non-root user, no secrets in layers or build arguments, `.dockerignore`
covers local files.

**Terraform, Helm, Kubernetes**
- Does the plan replace or destroy something that holds state? Ask for the plan output if you lack it.
- Wildcard permissions, public exposure, open ingress.
- Requests, limits, probes, replicas, and enough time for a graceful shutdown.
- Is every environment covered, or did only one get the new value?

**Rollout**
- Can it be rolled back once data or config has changed? What is the order between config and code?
- How would on-call notice that it broke? Does a renamed metric or label silence an alert or dashboard?

Pipeline status is evidence only if you looked at it. If you did not, say so under Coverage.
