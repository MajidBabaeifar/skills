# Test scenarios

Write Gherkin in the user's words, without function names. Sort every scenario by what you can prove:

- **Automated:** a test covers it. Name the test. Say it passes only if you saw the result.
- **Checked by hand:** someone ran it. Say on what platform, and that no test protects it.
- **Not done:** changed behaviour with no test and no run. Use a plain bullet when a gap is not a
  behaviour, such as a platform nobody tried or a test that may miss a regression.

Look for "Not done" actively. Go through every pseudocode block and ask about its error path, its limits,
every entry point it changed, and platforms nobody tried. Always show this group. If it is empty, write
"Nothing found" and what you checked.

- One scenario per behaviour. Use a Scenario Outline when only the values differ.
- Show at most five scenarios in total, choosing "Not done" first. Fold the others in `<details>`.
- When a group has many similar cases, one scenario and a sentence are enough.

## Example

**Automated** (`simulates_a_deeply_nested_step_in_parallel`)

```gherkin
Scenario: A parallel run with a deep step
  Given a step nested 1000 levels deep
  When I simulate it on 2 threads
  Then the run succeeds
```

**Not done**

```gherkin
Scenario: A failure inside a very long chain
  Given a chain of 1000 actions where one evaluates to false
  When I run the test
  Then the error points to the action that failed
```
