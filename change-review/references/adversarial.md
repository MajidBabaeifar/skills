# Adversarial risk

Assume someone is trying to misuse this change. For each new entry point, ask who can reach it, what they
control, and what they gain.

**1. Trace source to sink.** For injection and outbound-request findings, report only when
attacker-controlled data reaches the dangerous operation without an effective check in between.

| Usually attacker-controlled | Usually not |
| --- | --- |
| Request body, query, headers, cookies, path, uploads, webhooks, queue messages from outside, stored user content, model output, text from tickets or web pages | Constants, deploy-time config, environment variables, values the server generated |

In CI, branch names, MR titles and commit messages are attacker-controlled.

**2. Check these**
- **Authentication:** is the token, session or webhook signature really verified (signature, expiry,
  audience; `decode` is not `verify`)? Are reset tokens and session ids from a secure random source? Does
  a cookie-authenticated state change have CSRF protection? Does CORS reflect any origin with credentials?
- **Authorization:** is it checked on the server, for *this* object and tenant, on every path? Read where
  the router or middleware applies checks, then compare with sibling handlers: a check they make and this
  one omits is a candidate, and a guard added on one path must cover every path to the same resource.
- **Injection:** SQL, shell, path, template, HTML, log, header, deserialisation; and prompts, when a model
  can act: which untrusted text reaches it, and which tools, permissions and data does it hold?
- **Validators and allowlists:** substring, prefix or unanchored-regex matches, and any input the check
  accepts but its consumer reads differently (`trusted.com.evil.com`, `/public/../admin`).
- **Outbound requests:** can the user choose the host? Are redirects and internal addresses blocked?
- **Secrets and personal data:** in code, logs, errors, URLs, client bundles, image layers or artifacts,
  and in commits the net diff hides (a file added and deleted again on the branch is still pushed); a
  response that returns the whole record where a few fields were needed; a new third-party recipient; a
  new personal field the deletion path misses.
- **Removed or loosened checks:** find out why the check existed. That includes the guards on the change
  itself: lint, type and scanner config, code owners, required jobs. A suppression is a finding only when
  it hides a problem you can name.
- **Agent files:** instructions, hooks, permissions, MCP servers and skills (`CLAUDE.md`, `AGENTS.md`,
  `.claude/`, `.mcp.json`) act with a developer's rights. What does the edit make an agent run or ignore?
- **Abuse:** no rate or size limit, replay, races on balance or quota, expensive queries.
- **Supply chain:** a new package that is misspelt, unpinned, newly published or runs install scripts; a
  lockfile entry that changes without its manifest or resolves to an unusual host.

**3. Rule out false positives.** Parameterised queries, ORM filters and auto-escaped templates are safe
until bypassed: `raw`, `dangerouslySetInnerHTML`, string-built SQL, a request object passed whole as a
filter or model (`findOne(req.body)`, `update(req.body)`), a user-supplied URL in `href` or `src`.
Test-only code is no attack surface of the product, but it runs in CI and on laptops with credentials:
what it sends out still counts. A missing second layer is not a vulnerability while the first one holds.

**Severity.** If the attack needs more than an ordinary user account (an admin role, repository or
network access), name it and lower the severity one level. A committed credential is Major, and a Blocker
when you can see that the repository is public or that the key can write or reach production data; read
access to the repository does not lower it.

**Evidence** is the attack in steps: who sends what, where it lands, what they get. No working exploit
code. A hole already on the default branch or released, or a credential that may be real and is or may
be pushed, is exploitable whatever happens to this change. It keeps its table row or Pre-existing line;
also say so in one line above the Verdict, and that it does not belong in a merge-request comment.
Suggest the organisation's security process.
