# Correctness

**Against the intent**
- Map each acceptance criterion to the code that meets it. One that is missing or only partly met is
  Major, or a Blocker when it is what the change is for. A sentence in a commit message is intent, not a
  criterion: rate a gap against it by its consequence.
- Look for behaviour that changed without the ticket asking for it.

**In the code**
- Boundaries: empty, null, zero, one, many, duplicates, maximum, time zones, rounding.
- Failures: a timeout, a rejected promise, a partial write, a retry. Is the error swallowed, or turned
  into a success? Does a security or validation check fail open? Is a retried operation safe to repeat?
- State: concurrent requests, stale caches, ordering, idempotency, cleanup on the error path.
- Cost: queries or calls per item (a loop, a per-field resolver), a new filter or sort with no index
  behind it, unbounded reads, missing limits on data that grows.

**Outside the diff: searches to run**
- Changed signature, return value, default or error: search every caller.
- New field on a shared type: search every place that lists that type's fields, such as hashing,
  serialisation, `omit`/`pick`, redaction, equality and fixtures. Lists of fields to *skip* break silently.
- New enum value or status: search the switches and maps that must handle it.
- Renamed or removed key, route, event, metric or variable: search config, deploy manifests, compose
  files, alert rules, dashboards, docs and other languages.
- Moved or split file: search the importers of the old path, and check for a new import cycle.
- Deleted code: was it a bug fix? Check `git log -S`.
- Upgraded dependency, runtime or tool: read the release notes between the two versions (the description
  of an automated bump often carries them) for breaking changes and changed defaults, then search for
  uses of what changed. If you could not read them, say so under Coverage.
- Changed config value or flag: find the code that reads it. Check the unit and type it expects (seconds
  or milliseconds), the default when the key is absent, and whether every environment sets it. Does the
  flag's off path still work?

**Tests**
- Would a test fail if the new behaviour were broken? Invert the main condition in your head and name the
  test that goes red. For a refactor, name the existing test that fails if the move breaks something.
- Is the caller's use of a new helper tested, or only the helper?
- Do the assertions check results, or only that a mock was called?
- A deleted or skipped test, a loosened assertion, a regenerated snapshot: what did it stop protecting,
  and did the ticket ask for that?

A test that cannot fail for a bug you report belongs in that bug's Evidence and Fix, not in a row of its
own. Otherwise a missing or hollow test on a risky path (the depth list in step 2) is Major; on any other
path, report it only when a written repository rule requires the test (Minor). Where the repository has
no tests at all, or documents that such paths are not tested, raise no finding and name the untested
risky paths under Coverage.
