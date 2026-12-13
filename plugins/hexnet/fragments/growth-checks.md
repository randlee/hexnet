---
metadata:
  name: growth-checks
  description: What a Hexnet review hunts for in every assembly, so the code that remains is small, hardened and reusable.
---
Hunt for excess in every assembly in scope, whether or not it is over its budget:
- **Not needed.** Code, exports, dependencies or files with no requirement or owner decision behind them, and code nothing calls (dead code). An export used by a consuming repository is not dead.
- **Duplicated.** The same logic, wiring, error handling, decoder, constant or helper written twice, in this assembly or across the solution. The fix keeps one copy in the assembly that owns it.
- **Provided already.** Hand-written code a linked dependency already does (argument binding, retries, waits, serialization, lock handling). Name the dependency's feature.
- **In the wrong assembly.** Logic in a surface (a CLI, API host or other driving adapter), runtime wiring outside the composition root, logic or adapter decoding in a types assembly, non-configuration code in a configuration assembly.
- **Data written as code.** Tables (error ids, seed rows) that belong in data files or data-only constants.
- **Not reusable.** A design that only fits one caller where a small, general one would serve every caller in the solution, or a module that can't be used without pulling in unrelated assemblies.
- **Not hardened.** Guards that hide a failure instead of returning it as an error value, unbounded waits, poll loops, exceptions on input.

For every finding, estimate `lines_saved` (production lines removed from the finding's assembly) and, when code moves, `lines_added_elsewhere` with the destination assembly. Count production lines as the repository's roslyn-lint configuration does (not built yet: https://github.com/randlee/roslyn-lint/issues/47): non-blank, non-comment lines outside test code and data-only constants files *(proposed)*. When the scope has budgets, report each assembly's production lines, budget, and the total `lines_saved` if every finding is applied.
