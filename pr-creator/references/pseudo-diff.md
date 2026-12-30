# What it touches: the pseudocode diff

Show how the behaviour changed, as a `diff` block in plain pseudocode.

- Write one block per behaviour, not per file. Put the most important first.
- Above each block, put a plain title and the file names, each linked to its lines in the real diff.
- `-` is what the code did, `+` is what it does now. Unmarked lines are context.
- Use `if`, `for each`, `function`, and ordinary words. Leave out language syntax, types and library
  names, unless the name is the point.
- Keep real numbers, limits and error messages.
- Every `-` and `+` line must match something in the real diff, or a default that the diff replaces. Mark
  such a line "default". A reason is not code: put it in one sentence under the block.
- Aim for 15 lines or fewer per block.
- Write **Read this one closely** above a block that rewrites existing logic or removes a check, and say
  what to compare.
- Tests belong in the scenarios, not here.
- End with one line for the rest: renames, formatting, generated files, changelog.

## Example

**Parallel simulation** ([`main.rs`](https://github.com/owner/repo/pull/12/files#diff-<hash>R506))

```diff
  for each simulator thread:
-     start thread(stack = default, 2 MB):
+     start thread(stack = 64 MB):
          simulate(spec)
```

Each nested level uses stack, and 2 MB ran out between 1,000 and 2,000 levels.

## Links to the real diff

Each pseudocode block must lead to the exact lines it describes.

- **GitHub:** `<PR URL>/files#diff-<SHA-256 of the file path>R<line>`, or `R<first>-R<last>` for a range.
  `R` counts lines in the new version. For lines that were only removed, use `L` and the old line number.
- **GitLab:** `<MR URL>/diffs#<SHA-1 of the file path>_<old line>_<new line>`.
- The path is the full one from the repository root, without a newline: `printf %s "$path" | sha256sum`.
- Link the lines that matter most, not the import at the top. If a file has two important places, link both:
  `main.rs` ([start](...), [threads](...)).
- Take line numbers from the pushed version, and check that each one is inside the diff. Open one link to
  see that it lands in the right place.
