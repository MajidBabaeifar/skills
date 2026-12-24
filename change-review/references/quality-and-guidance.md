# Code quality and repository guidance

## Repository guidance

1. Read the instruction files that govern the changed paths: `CLAUDE.md`, `AGENTS.md`,
   `CONTRIBUTING.md`, `.claude/conventions/`, at the root and in each parent folder of a changed file,
   plus any README or docs section that states rules for contributors. A rule applies only to files
   below it.
2. Apply a team's shared conventions only when the repository shows it belongs to that team, and take
   only their rules about the code.
3. Report a breach only when you can quote the rule.
4. If the change edits one of these files, compare it with the base version (`git show <base>:./<path>` from the repository root).
   A rule it adds, drops or relaxes is itself under review: say so, and do not let it silently excuse
   the rest of the diff.
5. Check the reverse too: does the change make a README, runbook, example, changelog or instruction file
   wrong? Search the docs for renamed commands, flags, variables and paths, and for statements that a new
   value, status code or required field makes untrue. Report a doc sentence only if a reader who follows
   it after this change would do something wrong.
6. If the written rule and the surrounding code disagree, say so once under Coverage. Do not blame the change for it.

## Code quality

Report a quality problem only when you can name its cost: the bug it invites, or the next change it makes
harder.

- **Duplication:** search for an existing helper before accepting a new one, and name it.
- **Needless complexity:** options nobody passes, a layer with one caller, handling for impossible cases.
- **Misleading names or comments:** a name that says something other than what the code does. A name you
  merely like less is not a finding.
- **Leftovers:** dead code, debug output, commented-out blocks, a TODO without an owner or ticket.
- **Mixed purposes:** an unrelated refactor that hides the behaviour change. Suggest splitting it. A
  behaviour-neutral change outside the stated scope is not a finding.

Every suggestion names the move, such as "inline `X`" or "reuse `Y` from `z.ts`", never "clean this up".
