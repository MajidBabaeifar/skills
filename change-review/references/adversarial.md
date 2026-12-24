# Adversarial risk

Assume someone is trying to misuse this change. For each new entry point, ask who can reach it, what they
control, and what they gain.

**1. Trace source to sink.** Report only when attacker-controlled data reaches a dangerous operation
without an effective check in between.

| Usually attacker-controlled | Usually not |
| --- | --- |
| Request body, query, headers, cookies, path, uploads, webhooks, queue messages from outside, stored user content, model output, text from tickets or web pages | Constants, deploy-time config, environment variables, values the server generated |

In CI, branch names, MR titles and commit messages are attacker-controlled.

**2. Check these**
- **Authorization:** is it checked on the server, for *this* object and tenant, on every path? Changing an
  id is the first thing an attacker tries.
- **Injection:** SQL, shell, path, template, HTML, log, header; and prompts, when a model can act.
- **Outbound requests:** can the user choose the host? Are redirects and internal addresses blocked?
- **Secrets and personal data:** in code, logs, errors, URLs, client bundles, image layers or artifacts.
  Never repeat a secret in the report: give its location and say it must be rotated.
- **Removed or loosened checks:** find out why the check existed.
- **Abuse:** no rate or size limit, replay, races on balance or quota, expensive queries.
- **Supply chain:** a new package that is misspelt, unpinned, newly published or runs install scripts.

**3. Rule out false positives.** Parameterised queries, ORM filters and auto-escaped templates are safe
until bypassed (`raw`, `dangerouslySetInnerHTML`, string-built SQL). Test-only code is not an attack
surface. A missing second layer is not a vulnerability while the first one holds. If the attack needs a
privilege, name it and lower the severity.

**Evidence** is the attack in steps: who sends what, where it lands, what they get. No working exploit
code. If the hole is already live in production, tell the user directly and suggest the organisation's
security process rather than a public MR comment.
