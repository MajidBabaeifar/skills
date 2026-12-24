# Infrastructure and CI

Shared pipeline templates often already provide what looks missing, and their behaviour depends on the
pinned version: read the templates the pipeline includes (`include:`) before reporting a gap.

**Pipeline**
- Do the rules run the job when intended: MR, default branch, tag, schedule? Can a required job now be
  skipped, or fail without anyone noticing (`allow_failure`, `|| true`, a pipe where `pipefail` is off)?
  GitLab's runner turns `pipefail` on for inline scripts when the shell supports it; GitHub's default
  shell, a Dockerfile `RUN` and a script the job calls do not.
- Are images, templates and actions pinned to a version or digest?
- Are secrets masked, protected, and kept from pipelines that untrusted branches can start?
- Is each token or service account limited to what the job needs?

**Images:** small trusted base, non-root user, no secrets in layers or build arguments, `.dockerignore`
covers local files.

**Terraform, Helm, Kubernetes**
- Does the plan replace or destroy something that holds state? Ask for the plan output if you lack it.
- Wildcard permissions, public exposure, open ingress.
- Requests, limits, probes, replicas, and enough time for a graceful shutdown. A liveness probe that
  calls a dependency restarts every pod when that dependency is down.
- A changed label: if it is part of a Deployment's `spec.selector`, the upgrade fails (the selector is
  immutable); a Service or NetworkPolicy selector that no longer matches selects no pods.
- A changed ConfigMap or Secret reaches env vars and `subPath` mounts only when the pod restarts. Does
  the change trigger a restart (checksum annotation, new name)?
- `replicas` set on a workload an HPA scales: every apply resets the count.
- Is every environment covered, or did only one get the new value?

**Rollout**
- Can it be rolled back once data or config has changed? What is the order between config and code?
- How would on-call notice that it broke? Does a renamed metric or label silence an alert or dashboard?

Pipeline status is evidence only if you looked at it. If you did not, say so under Coverage.
