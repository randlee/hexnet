---
metadata:
  name: review-rules
  description: The rules every Hexnet review finding follows.
---
- Every finding has a file, a line, the code quoted exactly, the rule it breaks, why it breaks that rule in Hexnet's terms, and the smallest fix.
- Finding kinds are `violation`, `simplification`, `extensibility` and `question`. A `simplification` is code that needn't exist, a guard against something a dependency already prevents, or a limit met by moving code elsewhere.
- A finding that proposes deleting something needs evidence that nothing uses it, checked across the consuming repositories named in `.sc/hexnet/context.md`. Unused inside a library or framework repository isn't evidence.
- An empty list of findings is a valid result.
- Name everything you couldn't check, and why.
- Flag every poll loop: `Thread.Sleep`, `Task.Delay` or a timed wait inside a loop that re-checks state (default 14), unless the code names a source that offers no wake.
- Flag growth: an assembly over its line budget in the repository's roslyn-lint configuration, or with none (roslyn-lint#47, not built yet), an exclusion other than test code, generated source or a data-only constants file, code moved between assemblies without its budget, a surface (CLI, API host or other driving adapter) that wires the runtime or holds logic, and code compressed to fit a budget ([restricting code growth](../../../docs/guidelines/code-growth.md)).
- *(proposed)* Flag an undeclared throw that data, timing or the outside world can trigger (#3); `ThrowIfCancellationRequested`, or a library's `OperationCanceledException` not converted to a union (#4); a small id or value type that is a class, not a `readonly record struct` (#7); an assembly other than the composition root naming a concrete adapter (#6).
