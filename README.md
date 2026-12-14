# Hexnet

**Hexnet is hexagonal architecture (ports and adapters) with onion-style layering, plus four rules: flat layers, data over code, errors as values, one source of truth.**

It is the .NET sister of [Hexide](https://github.com/randlee/hexide).

This repository holds the architecture's shared decision records (ADRs) and its guidelines. A project adopts Hexnet by opting in to these records, or by adapting them as its own.

Status: draft. Everything here is Proposed, ported from Hexide at commit 23d8b21 on 12 Dec 2026, and stays Proposed until its owner approves it. Wording that .NET forced and the owner has not yet decided is marked *(proposed)*. The baseline is .NET 11 and C# 15.

## The pattern

- The core defines **ports**: public interfaces and plain types through which a capability is consumed.
- **Driven adapters** implement ports for one technology each: a store, a transport, a keychain, a clock.
- **Driving adapters** are thin surfaces that call the library: a CLI, a language binding, a server. They hold no logic.
- A **composition root**, the entry point, constructs the adapters and injects them. It is the only place that names a concrete adapter.
- The **dependency rule** holds: dependencies point inward and down. The core never names an adapter.

That much is standard hexagonal architecture with onion layering. Hexnet adds four rules.

| Rule | Meaning |
|---|---|
| Flat layers | Assemblies in the same layer do not depend on each other. A capability one sibling needs from another is a port in the layer below, implemented by one sibling and injected into the other. |
| Data over code | Things that vary (providers, models, formats, limits, policies) are values. Adding one is configuration or one new adapter, never an edit to existing code. |
| Errors as values | Every fallible operation returns a result value (a discriminated union). The kind of failure is a typed classification, separate from any retry loop. Code does not throw on any path that runtime data, timing or the outside world can trigger. |
| One source of truth | Each fact lives in one place: a constant, a table definition, a default, a rule. |

## Vocabulary

| Term | Meaning |
|---|---|
| Port | A public interface, or plain types, in a lower layer that a capability is consumed through |
| Driven adapter | An assembly that implements a port for one technology |
| Driving adapter | A thin surface that calls the library |
| Composition root | The entry point that builds adapters and injects them |
| Dependency rule | Dependencies point inward and down, never toward an adapter |
| Dependency inversion | A sibling needs a capability: the port goes below both, one implements it, it is injected into the other |
| Flat layer | Assemblies in one layer have no edges among themselves |

The unit of a layer is the assembly (project).

The name Hexnet never stands alone in a prompt or a review. State the definition line first and reason in the standard terms above.

## The defaults

A design starts from these. A departure is allowed and is stated with its reason.

1. One source of truth for every fact.
2. Errors are values; one error type per library surface, with stable ids. The pattern matters, not one library: a discriminated union or result value, such as the C# 15 `union` and `closed` forms in packages that target .NET 11. Code does not throw on any path that runtime data, timing or the outside world can trigger, because an exception at an unpredictable moment is too costly for performance-critical code; every such failure is a returned value, including an invalid argument and out-of-range input. A throw is allowed only where it is deterministic: it fires on every run of that path whatever the input, so the first test finds it (an unreachable switch arm, a broken composition at startup). In an extreme situation a throw may be part of a deliberate strategy; the strategy is declared where the throw is, ideally with an attribute, so a reader and the analyzer can see it. Otherwise exceptions are never control flow, and no hot path has a `try`/`catch` that is expected to fire. Driven adapters prefer non-throwing APIs (`TryParse`, `TryGetValue`, status-returning calls); they catch only where a library offers no such form, and convert to a union or result at that boundary. Cancellation follows the same rule: code checks `IsCancellationRequested` and returns a cancelled case, not `ThrowIfCancellationRequested`; an `OperationCanceledException` is caught only where a library call raises it. Open: exhaustive handling ([#2](https://github.com/randlee/hexnet/issues/2)), the adapter boundary ([#3](https://github.com/randlee/hexnet/issues/3)), cancellation conversion ([#4](https://github.com/randlee/hexnet/issues/4)).
3. Ports are public interfaces; adapters are `internal` implementations. `InternalsVisibleTo` is encouraged for testing, and a library may ship a testing companion package (for example `Feature.Testing`) that consumers reuse ([#5](https://github.com/randlee/hexnet/issues/5)).
4. Dependency rule: named layers, each assembly in one, depending only on lower layers; checked by a tool. No such tool exists yet ([#1](https://github.com/randlee/hexnet/issues/1)).
5. Flat layers: no dependency between assemblies of one layer.
6. Data over code.
7. Effects go through ports and are injected: network, clock, sleep, keychain, filesystem, randomness, logger, storage. The clock and sleep go through `TimeProvider` *(proposed)*. `Microsoft.Extensions.DependencyInjection` is allowed; Pure.DI (https://github.com/DevTeam/Pure.DI) is recommended, because its composition is generated without reflection and verified at compile time ([#6](https://github.com/randlee/hexnet/issues/6)).
8. Configuration is typed, resolved once at the composition root and passed in as values. `IOptions<T>` and `IConfiguration` are not used past the composition root, except by code that extends a configuration service.
9. Driving adapters are thin.
10. Small public surface; related parameters travel in one type; ids and validated values are value types: a `readonly record struct` or a source-generated value type. Value types for performance are encouraged; small types are `readonly record struct`, since boxing overhead depends on whether `T` is a value or reference type ([#7](https://github.com/randlee/hexnet/issues/7)).
11. Each assembly links only what it uses: smaller packages, conditional compilation, or trimming under Native AOT ([#9](https://github.com/randlee/hexnet/issues/9)).
12. Start from a reference implementation, in-house first.
13. Minimal: no code without a requirement that needs it.
14. One concurrency and cancellation model: async all the way, with `CancellationToken` for cancellation; `IAsyncEnumerable<T>` and `System.Threading.Channels` are the usual tools. A blocking wait wakes on the events that end it (data, cancellation, a deadline), never on a timer that re-checks state: no `Thread.Sleep`, `Task.Delay` or timed-wait loop around a flag. Polling is allowed only where the source offers no wake (an external process or a file with no notification), and the code says which source and why ([#8](https://github.com/randlee/hexnet/issues/8)).
15. Secrets are never logged and are bound to the destination they were configured for.
16. Extensible schema over shared stores: writes and reads are separate ports; each owner's tables carry their own schema version; a store may be shared and extended by several owners.
17. Abstraction is earned. An interface or wrapper is introduced when two or more implementations exist and the callers benefit; an effect's production adapter and its test double count as the two implementations, the reading consistent with default 7. Test doubles are generally hand-written fakes. A library is not wrapped in an abstraction of our own: where an imported package already provides the abstraction, use it (for example `TimeProvider` *(proposed)*). A case that is not clear is a recorded decision.
18. Private by default, boundary where it matters. Everything is `internal` unless a named consumer outside needs it. Visibility and the boundary check are two different tools: an `internal` item cannot be used outside its assembly; a boundary rule says a visible item must not be used by the assemblies it names. .NET has no "public to these assemblies only" level; `InternalsVisibleTo` is the nearest built-in. Each assembly states its allowed dependents, and the boundary check is mandatory wherever an item has to be public for one consumer and must stay closed to the rest. The boundary check is not built yet; a hexnet analyzer is planned ([#1](https://github.com/randlee/hexnet/issues/1)).
19. No flaky tests. A test's result depends only on the code and the inputs the test declares: no real time, sleeps, polling state under a short timeout, network, ambient environment, shared paths, unbounded waits or scheduling order. Every wait has a hang guard as its deadline: one value per repository (about five minutes, held as a setting and not a compile-time constant), far above any expected duration, that only ends a hung test and is never a pass/fail decision on a slow host; it is the one real-time bound a test may hold. Under a fake clock (`FakeTimeProvider` *(proposed)*) it stays a real-time bound (`Task.WaitAsync` uses the system clock), and a fake clock is for core tests only: a test that awaits real I/O runs on the real clock. A driven adapter's own tests use the real technology and synchronise on a handshake it emits; core tests never do. A deterministic test clock for .NET 10 is still to be found or built ([#11](https://github.com/randlee/hexnet/issues/11)). Patterns: [deterministic tests](docs/guidelines/deterministic-tests.md).

## Checks on every plan

- Read the sprint graph as the assembly graph. A chain or a diamond among sprints of one layer is sibling coupling until shown otherwise.
- For each edge in a dependency table, name the symbol that needs it. No symbol, no edge.
- For each sibling edge, name the port in the layer below, the adapter, and where the composition root injects it.
- An approved record does not settle a default: report the departure and the smaller design; the owner decides.
- Report the graph's width and critical path. A width of one on a multi-assembly layer is a finding.

## Adopting Hexnet

- **Opt in.** A project references a Hexnet record by id and version. Its own layering record then states only its layer table and its departures.
- **Adapt.** A project copies a record and amends it as its own, marked as derived from the Hexnet record and version.

## Records

| Id | Title | Status |
|---|---|---|
| [ADR-HXN-0001](docs/adrs/ADR-HXN-0001.md) | The Hexnet pattern and its vocabulary | Proposed |
| [ADR-HXN-0002](docs/adrs/ADR-HXN-0002.md) | Named layers, the dependency rule and flat layers | Proposed |

Guidelines (Proposed): [deterministic tests](docs/guidelines/deterministic-tests.md), [cross-repo responsibilities](docs/guidelines/cross-repo.md), [restricting code growth](docs/guidelines/code-growth.md). Hexide's Rust-Python and Rust-Monty guidelines have no Hexnet counterpart.

Plugin (Proposed): [`plugins/hexnet/`](plugins/hexnet/) holds the agents `hexnet-design-architect` (standing architect across leads and repositories) and `hexnet-reviewer` (read-only review returning fenced JSON), composed with sc-compose from shared fragments, and the `hexnet-reviewing` skill that renders a review as an XHTML report ([#10](https://github.com/randlee/hexnet/issues/10)). Design: [hexnet-reviewer](docs/design/hexnet-reviewer.md). Install in Claude Code: `/plugin marketplace add randlee/hexnet`, then `/plugin install hexnet@hexnet`.

Open requirements: [hexnet issues](https://github.com/randlee/hexnet/issues).

Planned: ports, adapters, the composition root and injected effects; errors as values; data over code and configuration; one source of truth; extensible schema over shared stores.
