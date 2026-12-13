# Restricting code growth

Status: Proposed. Ported from Hexide `docs/guidelines/code-growth.md` at commit 23d8b21 on 12 Dec 2026.

A size budget only works if the count is honest, every assembly has one, and nothing merges past it unnoticed. In Hexide's Rust repositories, one phase reached 2 to 6 times its per-crate budgets in four days because the check only warned, the counter counted test files as production, and code moved between crates without its budget. Hexnet adopts the same rules for assemblies.

The counter and the gate are not built yet. roslyn-lint has no line-budget feature ([randlee/roslyn-lint#47](https://github.com/randlee/roslyn-lint/issues/47)). Until it does, this guideline states the rules the gate will enforce.

## 1. Every assembly has a budget, and the gate fails past it

- Each repository's roslyn-lint configuration holds one production-line budget per assembly. That table is the only place a budget lives. *(proposed: one table in the repository's roslyn-lint configuration; the file and its format depend on the feature in roslyn-lint#47)*
- CI fails when an assembly is over its budget or has none. There is no warning mode and no override flag.
- Only the owner raises a budget. The configuration file is in CODEOWNERS with the owner as required reviewer, so a budget change cannot merge without the owner.
- Over budget without the owner's approval does not merge.
- Every wave close reports the table: assembly, production lines, budget.

## 2. What is counted

Production lines are counted by roslyn-lint once the feature exists. Two things are excluded, and nothing else is a rule:

- **Test code.** In .NET, tests live in separate test projects, so Hexide's inline-test rules do not apply. Test projects are not counted.
- **Data-only constants files.** A file holding only `const` and `static readonly` fields, listed by path in the configuration's exclusions with its reason. A constants file that gains a method, property, constructor or type declaration other than the one holding the fields loses its exclusion.

No other path is excluded. Exclusions live only in the roslyn-lint configuration, never in a gate script.

Generated files (source-generator output, `*.g.cs`, `*.Designer.cs`): Hexide excludes only test code and data-only constants files, and says nothing about generated code. *(proposed .NET adaptation, for the owner to approve: generated files are excluded from the count. Until the owner approves, they are counted.)*

## 3. No games with formatting

- `dotnet format --verify-no-changes` runs in CI. *(proposed: the .NET counterpart of Hexide's `cargo fmt --check`)*
- Blank and comment lines are never counted, so moving code into comments or long lines buys nothing; compressing code to fit a budget is a review finding.

## 4. Check the counter

A count nobody has checked is not evidence. When a budget is first set, and whenever an assembly's count jumps, compare the counter's per-assembly total with an independent count of the same commit. A test file counted as production is a counter defect: fix or file it, don't widen the budget.

## 5. The budget follows the code

- Moving code between assemblies moves its budget in the same commit: the source assembly's budget goes down and the destination's goes up by the lines moved, and the owner approves both numbers.
- Deleting an assembly does not delete its budget silently. The budget either moves with the code or is retired, and the owner approves which.

## 6. Every feature is accounted for

For each assembly over or near its budget, keep a table with one row per feature:

| Feature | Lines | Source |
|---|---|---|
| what it does, in a few words | measured at a named commit | the owner's ruling with date, or the agent or team that added it |

A feature whose source is not an owner's ruling is unapproved until the owner says otherwise. Agents never extend an owner's approval to cover something it did not say, and never present their own ruling as the owner's.

## 7. Where code belongs

- **Surfaces are thin.** A CLI parses arguments and prints. A binding converts values and calls the library. Neither wires the runtime itself or holds logic.
- **One composition root.** The runtime is wired in one place, and every surface calls it.
- **Configuration assemblies are small.** They load and validate settings. Key lookup, resolution, planning and diagnostics are not configuration, and shared business logic belongs in the assembly that owns that behaviour, not in the configuration assembly. *(proposed: Hexide names the Rust configuration and runtime products here; Hexnet states only the rule)*
- **Types assemblies hold types and port interfaces.** Retry engines, assembling of values, validation and adapter decoding are logic and live in the assembly that owns that behaviour.
- **Data over code.** Tables (error ids, seed rows) are data files or data-only constants, not code.

## 8. Before adding code

Ask the first check: does this code need to exist? A dependency that already does the job, a lower layer that already offers it, or a requirement nobody stated each answer no.
