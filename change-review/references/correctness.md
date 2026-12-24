# Correctness

**Against the intent**
- Map each acceptance criterion to the code that meets it. Report one that is missing or only partly met.
- Look for behaviour that changed without the ticket asking for it.

**In the code**
- Boundaries: empty, null, zero, one, many, duplicates, maximum, time zones, rounding.
- Failures: a timeout, a rejected promise, a partial write, a retry. Is the error swallowed, or turned
  into a success? Does a security or validation check fail open?
- State: concurrent requests, stale caches, ordering, idempotency, cleanup on the error path.
- Cost: queries or calls inside a loop, unbounded reads, missing limits on data that grows.

**Outside the diff: searches to run**
- Changed signature, return value, default or error: search every caller.
- New field on a shared type: search every place that lists that type's fields, such as hashing,
  serialisation, `omit`/`pick`, redaction, equality and fixtures. Lists of fields to *skip* break silently.
- New enum value or status: search the switches and maps that must handle it.
- Renamed or removed key, route, event or variable: search config, docs, dashboards and other languages.
- Deleted code: was it a bug fix? Check `git log -S`.

**Tests**
- Would a test fail if the new behaviour were broken? Invert the main condition in your head and name the
  test that goes red. If there is none on a risky path, that is a finding.
- Is the caller's use of a new helper tested, or only the helper?
- Do the assertions check results, or only that a mock was called?

A missing test is Major only when the untested path is risky; otherwise Minor.
