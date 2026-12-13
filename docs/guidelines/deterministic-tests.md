# Deterministic tests: the flaky-test ban and how to meet it

Status: Proposed (draft), ported from Hexide `docs/guidelines/deterministic-tests.md` at commit 23d8b21 on 12 Dec 2026. The baseline for Hexnet examples is .NET 11. The nine example tests below were compiled together as one TUnit test project on .NET 10 and run three times, all nine passing each time: .NET SDK 10.0.404, `net10.0`, C# 14, `TUnit` 1.92.1 on Microsoft.Testing.Platform, `Microsoft.Extensions.TimeProvider.Testing` 11.1.0, on macOS 27.2.1. They have not yet been run on .NET 11. The adapter example starts `/bin/sh` and runs on POSIX only.

Test framework: Hexnet's examples use TUnit; xUnit is acceptable. The examples use only `[Test]` and `Assert.That(...)` from TUnit, so they translate to xUnit by changing the attribute and the assertions. TUnit forces one difference: its assertions are awaited (`await Assert.That(x).IsEqualTo(y)`; an assertion that is not awaited never runs), so every test is `async Task`. TUnit runs tests in parallel by default; the rules below (no shared mutable state, a unique directory per test, the environment as a value) already make that safe, and no test here needs `[NotInParallel]`.

Hexnet is hexagonal architecture (ports and adapters) with onion-style layering, plus four rules: flat layers, data over code, errors as values, one source of truth. This guideline gives the patterns for [default 19](../../README.md) (no flaky tests).

## The rule

A test's result depends only on the code under test and the inputs the test declares. A test that can pass and fail on the same commit is a defect in the test or in the design, and is fixed, never retried, skipped or given a longer timeout.

This follows from default 7: effects reach core code as injected values. A test supplies its own values for those effects, so nothing real is left to vary.

## What a test must not depend on

| Source of flakiness | Instead |
|---|---|
| Real time (`DateTimeOffset.UtcNow`, `DateTime.Now`, `Stopwatch`, the wall clock) | an injected `TimeProvider` the test controls (`FakeTimeProvider`); the only real-time bound in a test is the hang guard |
| Sleeping to "let something happen" (`Thread.Sleep`, `Task.Delay` on the real clock) | an event: a `TaskCompletionSource`, a `Channel<T>`, a `SemaphoreSlim`, awaiting the task, a condition the code signals |
| Polling a state change (spinning on `Task.Yield`, re-reading a counter) under a short timeout | the code signals the change and the test waits on the signal; where production has no signal, a test-only hook (below) |
| A wait with no deadline | every wait has the hang guard as its deadline: reaching it means the test hung, and the failure reports the state captured so far |
| The network, or a real external service | an injected sender, or a loopback server the test owns, bound to port 0; an adapter's own tests are the exception (below) |
| The ambient environment (variables, home directory, the user's keychain), in the process or in a child it starts | the environment is passed in as a value; the test builds it, and a child process gets only that environment |
| Fixed or shared paths | a unique temporary directory per test, removed at the end |
| Thread or task scheduling order | assert on results, not on interleavings; where order matters, the code enforces it and the test waits on the signal |
| Randomness | an injected source, seeded by the test |
| Other tests' leftovers (statics, global loggers, shared databases) | no shared mutable state between tests; a global that must exist is initialised once and never asserted on |

## The hang guard

Every wait in a test has a deadline, and the deadline only ends a hung test. It is not a measurement:

- It is far above any duration the test expects: one value per repository, five minutes by default.
- Reaching it is never a pass/fail decision on a slow host. A test that passes on a fast machine and fails on a loaded one because a bound was tight has a real-time dependency, and the fix is an event, not a larger bound.
- A failure at the guard reports the state captured so far (output read, signals seen), so a hang can be diagnosed without a rerun.
- It is a setting, not a compile-time constant: test code reads it from one static property, never a `const` or a literal at the call site. How a run supplies a value other than the default (test run configuration) is open *(proposed)*; whatever the mechanism, the value is declared in the run's configuration and passed in explicitly, never read from an ambient environment variable inside a test.
- TUnit's own `[Timeout(ms)]` attribute is not used as the hang guard: it bounds the whole test rather than each wait, so a hang there reports no captured state, and its argument is a literal at each use.
- In .NET the guard is always real: `Task.WaitAsync(HangGuard)` runs on the system clock, also in a test that drives a `FakeTimeProvider`. That costs nothing, because a test that does not hang completes long before it. Hexide's guard is virtual under tokio's paused clock; .NET has no counterpart (see "Time and cancellation in async code").

The setting has one source of truth per repository *(proposed)*: one static property in the repository's test-support code, not redefined per project or test file. Hexide puts it in a shared crate; Hexnet has no shared test package (see "Shared test tools").

```csharp
namespace Example.Testing;

/// The one definition of the hang guard in this repository.
public static class TestSupport
{
    /// Ends a hung test; never a pass/fail decision on a slow host. A setting, five minutes by default.
    public static TimeSpan HangGuard { get; } = TimeSpan.FromMinutes(5);

    /// Awaits a task with the hang guard as the only deadline; a hang reports what was captured.
    public static async Task<T> Guarded<T>(Task<T> task, object captured)
    {
        try
        {
            return await task.WaitAsync(HangGuard);
        }
        catch (TimeoutException)
        {
            throw new TimeoutException($"hang guard: still pending after {HangGuard}; captured {captured}");
        }
    }
}
```

## Pattern: time as an injected value

The code takes the clock as a value: a `TimeProvider`. It reads the time with `GetUtcNow` or `GetTimestamp` and waits with the overloads that take one: `Task.Delay(TimeSpan, TimeProvider, CancellationToken)`, `new CancellationTokenSource(TimeSpan, TimeProvider)`, `new PeriodicTimer(TimeSpan, TimeProvider)`, `Task.WaitAsync(TimeSpan, TimeProvider)`. Production passes `TimeProvider.System`; a test passes a `FakeTimeProvider` and moves it with `Advance`. A retry loop with long holdoffs then runs in microseconds and always the same way.

Hexide has separate sync and async patterns here. .NET code that waits is async, so one pattern covers both.

```csharp
using Microsoft.Extensions.Time.Testing;
using static Example.Testing.TestSupport;

namespace Example.Time;

public static class Retry
{
    /// Code under test: never reads DateTimeOffset.UtcNow or calls Thread.Sleep itself.
    public static async Task<DateTimeOffset> RetryAfterAsync(
        TimeProvider time, TimeSpan delay, CancellationToken cancel)
    {
        await Task.Delay(delay, time, cancel);
        return time.GetUtcNow();
    }
}

public class RetryTests
{
    [Test]
    public async Task Waits_the_full_delay()
    {
        var time = new FakeTimeProvider();
        var start = time.GetUtcNow();
        var retry = Retry.RetryAfterAsync(time, TimeSpan.FromHours(1), CancellationToken.None);
        time.Advance(TimeSpan.FromHours(1)); // the test moves the clock; nothing else does
        var end = await retry.WaitAsync(HangGuard);
        await Assert.That(end - start).IsEqualTo(TimeSpan.FromHours(1));
    }

    [Test]
    public async Task A_timer_fires_only_when_its_time_is_reached()
    {
        var time = new FakeTimeProvider();
        var delay = Task.Delay(TimeSpan.FromHours(1), time);
        time.Advance(TimeSpan.FromHours(1) - TimeSpan.FromMilliseconds(1));
        await Assert.That(delay.IsCompleted).IsFalse(); // Advance runs due timers before it returns
        time.Advance(TimeSpan.FromMilliseconds(1));
        await Assert.That(delay.IsCompleted).IsTrue();
    }
}
```

The clock and every wait come from the one injected `TimeProvider`. Code that reads the injected clock but waits with `Task.Delay(TimeSpan)` (no provider) or `Thread.Sleep` leaks real time into every test that uses it: the test reads a fake clock and then really waits, or hangs until the guard because the fake clock never reaches a real timer.

### One clock everywhere

`FakeTimeProvider` moves only what is read or created through it: `GetUtcNow`, `GetTimestamp`, `GetElapsedTime` and its timers. `DateTimeOffset.UtcNow`, `Stopwatch` and `Environment.TickCount64` keep real time. Code tested under a fake clock reads one clock everywhere. A deadline taken from `DateTimeOffset.UtcNow` and compared with `time.GetUtcNow()` mixes the two, and the test's result depends on how fast the host is.

### A negative step

`Advance` runs the timers that come due before it returns, so a `Task.Delay` on the fake clock is complete or not as soon as `Advance` returns (the second test above). Code that continues after the delay runs later, as a continuation. A test that asserts "nothing has happened yet" in that code does so only after the code has signalled that it is waiting (a test hook, as below), then advances short of the deadline and checks the signal has not arrived. A check after `Task.Yield` alone can pass when the code is wrong.

## Pattern: cancellation as an event

A cancel is a signal the waiter awaits, not a flag polled between sleeps: a `CancellationToken` passed to the wait. The test cancels and then awaits the task; it never sleeps to "give the task time". Under the owner's rule, `OperationCanceledException` is caught at an appropriate layer and converted to a result value ([#4](https://github.com/randlee/hexnet/issues/4)); here that layer is the wait itself.

```csharp
using Microsoft.Extensions.Time.Testing;
using static Example.Testing.TestSupport;

namespace Example.Cancel;

public enum HoldOff { Elapsed, Cancelled }

public static class Backoff
{
    /// Cancellation is an event, and its exception becomes a value here, at the boundary of the wait.
    public static async Task<HoldOff> HoldOffAsync(TimeSpan delay, TimeProvider time, CancellationToken cancel)
    {
        try
        {
            await Task.Delay(delay, time, cancel);
            return HoldOff.Elapsed;
        }
        catch (OperationCanceledException) when (cancel.IsCancellationRequested)
        {
            return HoldOff.Cancelled;
        }
    }
}

public class HoldOffTests
{
    [Test]
    public async Task Holds_off_for_the_delay()
    {
        var time = new FakeTimeProvider();
        var holdOff = Backoff.HoldOffAsync(TimeSpan.FromHours(1), time, CancellationToken.None);
        time.Advance(TimeSpan.FromHours(1));
        await Assert.That(await holdOff.WaitAsync(HangGuard)).IsEqualTo(HoldOff.Elapsed);
    }

    [Test]
    public async Task Cancel_ends_the_hold_off()
    {
        var time = new FakeTimeProvider();
        using var cancel = new CancellationTokenSource();
        var holdOff = Backoff.HoldOffAsync(TimeSpan.FromHours(1), time, cancel.Token);
        cancel.Cancel();
        // The hang guard is the deadline, not a delay; the clock never moves.
        await Assert.That(await holdOff.WaitAsync(HangGuard)).IsEqualTo(HoldOff.Cancelled);
    }
}
```

## Pattern: time and cancellation in async code *(proposed)*

Hexide uses tokio's paused clock: with it, time advances when the test advances it or, by itself, when every task is idle, so `#[tokio::test(start_paused = true)]` runs a test's timers in order without the test stepping them. .NET has no direct equivalent. `FakeTimeProvider` does not advance by itself when all tasks are idle; it moves only on `Advance`, `SetUtcNow`, or by `AutoAdvanceAmount` each time the clock is read. A task waiting on a fake timer the test never advances waits until the hang guard.

The rule that follows:

- A core test, where every effect is injected, runs on `FakeTimeProvider` and advances it explicitly, step by step, to each point it asserts on. It waits on events (awaiting a task, a channel, a `TaskCompletionSource`) under the hang guard.
- An adapter test, which awaits real I/O (a subprocess, a pipe, a socket), runs on the real clock, `TimeProvider.System`. Its only timer is the hang guard.
- Where an adapter test must step through a long timer after a real handshake (an idle timeout, a retry holdoff), prefer splitting it: a core test of the timer logic on the fake clock, and an adapter test of the real handshake on the real clock. An adapter may take a `TimeProvider` for that purpose; the test then advances it only once the real handshake has completed.

Hexide's other sections on the paused clock (rounding to the timer tick, the multi-thread runtime, `spawn_blocking`, pausing and resuming within one test) describe tokio and have no .NET counterpart. Whether Hexnet should build or adopt a clock that advances by itself when all tasks are idle is open research ([#11](https://github.com/randlee/hexnet/issues/11)).

## Pattern: a test-only signal where production has none

A test that must see a state change waits on a signal the code sends, never on a loop that yields or re-reads a counter until a short timeout. Where production code has no such signal and needs none, a minimal hook sends it. The hook carries no logic and is recorded with its reason.

.NET has no counterpart to compiling the hook out of release builds as Hexide does. The direct reading *(proposed)*: the hook is an `internal` overload or parameter, reached from the test assembly through `InternalsVisibleTo` (which the owner encourages for testing, [#5](https://github.com/randlee/hexnet/issues/5)). The public signature does not change, and production passes no hook.

Under default 17 the hook is not an abstraction: it is not an interface or a wrapper, it has no second implementation, and it needs no test of its own. It is the code under test reporting an event.

```csharp
using System.Threading.Channels;
using static Example.Testing.TestSupport;

namespace Example.Hook;

public static class Worker
{
    /// Sums the jobs it receives. Production has no per-job signal.
    public static Task<long> RunAsync(ChannelReader<int> jobs) => RunAsync(jobs, processed: null);

    /// Test-only hook: internal, reached from the test assembly through InternalsVisibleTo.
    internal static async Task<long> RunAsync(ChannelReader<int> jobs, ChannelWriter<int>? processed)
    {
        long total = 0;
        await foreach (var job in jobs.ReadAllAsync())
        {
            total += job;
            processed?.TryWrite(job);
        }
        return total;
    }
}

public class WorkerTests
{
    [Test]
    public async Task Each_job_is_processed()
    {
        var jobs = Channel.CreateUnbounded<int>();
        var processed = Channel.CreateUnbounded<int>();
        var worker = Worker.RunAsync(jobs.Reader, processed.Writer);
        await jobs.Writer.WriteAsync(7);
        await Assert.That(await processed.Reader.ReadAsync().AsTask().WaitAsync(HangGuard)).IsEqualTo(7); // never spin
        jobs.Writer.Complete();
        await Assert.That(await worker.WaitAsync(HangGuard)).IsEqualTo(7);
    }
}
```

## Pattern: the environment and the filesystem as values

```csharp
public static class Config
{
    /// Code under test takes the environment; it never calls Environment.GetEnvironmentVariable.
    public static string? ApiKey(IReadOnlyDictionary<string, string> environment, string name) =>
        environment.TryGetValue(name, out var value) && value.Length > 0 ? value : null;
}

public class ConfigTests
{
    [Test]
    public async Task An_empty_value_is_absent()
    {
        var environment = new Dictionary<string, string> { ["KEY"] = "" };
        await Assert.That(Config.ApiKey(environment, "KEY")).IsNull();
    }
}
```

A child process inherits the parent's environment unless it is told not to, so the same rule covers the children code starts: clear `ProcessStartInfo.Environment` and set the declared one explicitly (on Windows the declared set may need to include variables the child cannot start without, such as `SystemRoot`). Otherwise a change on the host, such as a different SDK after an update, leaks into the child and into the result.

```csharp
using System.Diagnostics;

public static class Children
{
    /// Starts a child with exactly the environment passed in; nothing is inherited.
    public static ProcessStartInfo Child(string program, IReadOnlyDictionary<string, string> environment)
    {
        var start = new ProcessStartInfo(program) { UseShellExecute = false };
        start.Environment.Clear();
        foreach (var (name, value) in environment)
            start.Environment[name] = value;
        return start;
    }
}

public class ChildTests
{
    [Test]
    public async Task The_child_sees_only_the_declared_environment()
    {
        var environment = new Dictionary<string, string> { ["PATH"] = "/usr/bin" };
        var start = Children.Child("tool", environment);
        await Assert.That(start.Environment).IsEquivalentTo([new KeyValuePair<string, string?>("PATH", "/usr/bin")]);
    }
}
```

For files, each test creates its own temporary directory and passes the path in. A test never writes to a fixed path, the home directory or the repository.

```csharp
[Test]
public async Task Each_test_has_its_own_directory()
{
    var directory = Directory.CreateTempSubdirectory("dt-");
    try
    {
        var path = Path.Combine(directory.FullName, "state.txt");
        File.WriteAllText(path, "one");
        await Assert.That(File.ReadAllText(path)).IsEqualTo("one");
    }
    finally
    {
        directory.Delete(recursive: true);
    }
}
```

## Adapter tests: the real technology, synchronised on its handshake

Core tests never start a real process, server or service: they inject a double. A driven adapter's own tests are the opposite case. They exist to show the adapter works with the real technology, so they use it: a real subprocess, a real interpreter, a real signal and shutdown, in an isolated CI job where the technology needs one.

They stay deterministic the same way:

- The test synchronises on a handshake the real technology emits: a ready line on stdout, end of file on a pipe, a ready file in the test's temporary directory. It never sleeps to give the process time to start, and never polls for readiness.
- The only timer is the hang guard. A fixed short timeout over a real process (`WaitForExit(30000)`) is a real-time dependency.
- They run on the real clock, never on a fake one.
- The child's environment and paths are built by the test, as above.

```csharp
using System.Diagnostics;
using static Example.Testing.TestSupport;

public class AdapterTests
{
    [Test] // real clock: the handshake is real I/O
    public async Task Child_handshakes_then_stops_on_end_of_file()
    {
        var start = Children.Child("/bin/sh", new Dictionary<string, string>()); // POSIX
        start.ArgumentList.Add("-c");
        start.ArgumentList.Add("echo ready; cat; echo bye");
        start.RedirectStandardInput = true;
        start.RedirectStandardOutput = true;
        using var child = Process.Start(start)!;
        var captured = new List<string?>();

        async Task<string?> NextLine()
        {
            var line = await Guarded(child.StandardOutput.ReadLineAsync(), string.Join("|", captured));
            captured.Add(line);
            return line;
        }

        await Assert.That(await NextLine()).IsEqualTo("ready"); // the handshake, not a sleep
        child.StandardInput.Close();             // end of file is the stop signal
        await Assert.That(await NextLine()).IsEqualTo("bye");
        await Assert.That(await NextLine()).IsNull();           // end of file
        await child.WaitForExitAsync().WaitAsync(HangGuard);
        await Assert.That(child.ExitCode).IsEqualTo(0);
    }
}
```

Hexide's "Patterns in Python" section is not ported: Hexnet has no Python binding.

## What reviewers flag

- A call to the real clock, a sleep, the environment or the network inside a test or inside core code.
- A wait, await, join or channel read with no deadline.
- A short real-time bound over a subprocess or other real work (`WaitForExit(30000)`, a 30 s `WaitAsync`, a 30 s constant, a `[Timeout]` attribute): the only real-time bound is the hang guard.
- A loop that yields, sleeps or re-reads state until a short timeout, in place of a signal.
- A deadline in one clock compared with a reading of another.
- A `FakeTimeProvider` driving a test while it awaits real I/O.
- A child process started with the inherited environment.
- A retry, rerun or quarantine of a failing test; a raised timeout given as a fix.
- Setting or faking a marker that only the test runner or CI sets, to force a gated test to run outside the job it is gated to.
- An assertion on elapsed real time.

## Shared test tools

Hexide shares a crate of test tools across projects. Hexnet has no shared test package yet; porting it is out of scope today. Until one exists, each repository defines the hang guard once in its own test-support code, with the helpers it needs (the guarded wait, the declared-environment child), and does not redefine them per project or test file *(proposed)*. For time, `FakeTimeProvider` is the clock; a repository does not build another.

A library may ship a testing companion package for its consumers (for example `Feature.Testing`, a class of helper methods), as the owner allows ([#5](https://github.com/randlee/hexnet/issues/5)).

## Naming

One name per thing, the same in every repository, so a gate hit, an exception and a report line can be matched by name alone:

| Thing | Name |
|---|---|
| The hang guard | `HangGuard`, a static `TimeSpan` property, defined once per repository *(proposed)* |
| A project's own test tools for its consumers | the package `<Project>.Testing` *(proposed)* |
| A preflight gate | `DT-1` to `DT-8` (below); the id never changes and is never reused |
| An exception to a gate | an entry in `.sc/hexnet/exception.yaml` with `rule: deterministic-tests DT-<n>` |

## Preflight gates

A repository runs these gates before review, over test code and core code. Each is a search; any hit fails its gate unless an exception covers it. An exception is an entry in `.sc/hexnet/exception.yaml` (the repository's one list of Hexnet exceptions) whose `applies_to` is the file and whose `rule` is `deterministic-tests DT-<n>`, with its `statement`, `reason` and `source`. An inline comment is not an exception. The only exception the guideline expects is an adapter test's real handshake.

The gate ids keep Hexide's numbering; what each searches for is the .NET reading *(proposed)*. No tool runs them yet: roslyn-lint implements none of them, and existing analyzers cover only part (Meziantou MA0042 for blocking calls such as `Thread.Sleep` in async methods; VSTHRD002, VSTHRD103 and CA1849 for sync-over-async).

| Gate | Fails on |
|---|---|
| DT-1 | `Thread.Sleep` in a test; `Task.Delay` in a test without a `TimeProvider` argument |
| DT-2 | a duration literal used as a real-time bound in a test (the deadline of a `WaitAsync`, `Wait`, `WaitForExit`, `CancelAfter` or `CancellationTokenSource` on the real clock), other than `HangGuard`; a duration passed to a `FakeTimeProvider` or as data is not a bound |
| DT-3 | an await, `Wait()`, `Result`, `Join()`, `WaitForExitAsync()` or channel read over a completion with no `HangGuard` deadline |
| DT-4 | a `FakeTimeProvider` in a test that starts a process, opens a socket or reads a pipe |
| DT-5 | `DateTime.Now`, `DateTime.UtcNow`, `DateTimeOffset.UtcNow`, `Stopwatch` or `Environment.TickCount` in core code, outside `TimeProvider.System` at the composition root |
| DT-6 | a `ProcessStartInfo` whose `Environment` is not cleared |
| DT-7 | a `HangGuard` defined more than once in a repository |
| DT-8 | Hexide's DT-8 checks tokio's `pause()` and has no .NET counterpart; the id is reserved and not reused |

A gate that a plain text search cannot decide (DT-2, DT-3 and DT-4 need to know how a value is used or what a test awaits or starts) is run as a syntax-aware search (a Roslyn analyzer), never left to a reviewer's reading.

## Reporting

The gate report has the shape Hexide uses for its evidence reports, the shape every evidence report converges on. Hexnet has no report tooling for it yet *(open)*. How a repository runs its tests does not change; only the report its runner's output is turned into.

- **One folder per report:** `site/reports/<family>/<YYYYMMDDTHHMMSSZ>-v<version>-<sha8>/`, here `<family>` = `deterministic-tests`, committed and pushed with the code as the permanent record.
- **Source:** `results.json` with the full `commit`, `version`, `status` (PASS or FAIL), `counts` and one entry per check; here a check is a gate `DT-<n>` with each hit as `path:line` and the exception id that excuses it. The runner's raw output is kept beside it.
- **Rendered:** `sc-compose render --strict` renders `report.html` and one panel per run (a host, platform or configuration) from `results.json`; several runs of the same commit land in the same report. The family's `index.html` and `index.json` are regenerated from `*/results.json`, never edited by hand.
- A FAIL is reported the same way as a PASS. A run that cannot complete records which check did not run and why, and is never a PASS.

## Release gating

*(open)* Hexide enforces this gate in its release preflight, through release tooling that Hexnet does not have. When Hexnet gets a release gate, it reads the newest report from git at the release commit and checks status, counts and required files, with these two rules:

- **Fresh, not identical:** the report's commit must be an ancestor of the release commit with nothing that can change the result changed since (`git diff --quiet <commit> HEAD -- <source and test paths>`). Requiring the same commit would force a full rerun for a publish-only fix (release config, workflows, docs); this reuses the evidence.
- **Says what to run:** a failing check states why (no report, FAIL, or which path changed since which commit) and names the command that produces the report.
