# What it touches: the pseudocode diff

Show how the behaviour changed, as a `diff` block in plain pseudocode.

- Write one block per behaviour, not per file. Put the most important first.
- Above each block, put a plain title and the file names.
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

**Parallel simulation** (`main.rs`)

```diff
  for each simulator thread:
-     start thread(stack = default, 2 MB):
+     start thread(stack = 64 MB):
          simulate(spec)
```

Each nested level uses stack, and 2 MB ran out between 1,000 and 2,000 levels.
