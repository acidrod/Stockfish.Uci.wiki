[Documentation home](https://github.com/acidrod/Stockfish.Uci/wiki) · [Getting started](https://github.com/acidrod/Stockfish.Uci/wiki/Getting-Started) · [API reference](https://github.com/acidrod/Stockfish.Uci/wiki/API-Reference)

## Installation and startup

| Symptom or exception | What to check |
| --- | --- |
| `FileNotFoundException` during `StartAsync` | Verify the full path points to the actual executable, not a directory or command on `PATH`. |
| `ArgumentException` constructing `StockfishEngineOptions` | Use an absolute, nonempty executable path. |
| `InvalidOperationException` when launching | Verify OS/CPU compatibility, permissions and executable integrity. Use the OS error message. |
| Startup `TimeoutException` | Confirm the executable supports UCI and responds to `uci` / `isready`; check the startup timeout and diagnostics. |
| `UciProtocolException` at initialization | Engine response is missing, malformed or unexpected. Confirm a supported engine and inspect the offending line if present. |
| NuGet restore cannot find a version | Check the exact [package version](https://www.nuget.org/packages/Stockfish.Uci/0.1.1), .NET target and configured package sources. |

Follow the [Stockfish installation guide](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/docs/installing-stockfish.md) for platform-specific setup. Use a trusted engine binary, never an executable path supplied by an untrusted user.

## Analysis

| Symptom or exception | What to check |
| --- | --- |
| Position argument rejected | Use `startpos` or `fen` plus all six FEN fields, optionally followed by `moves` and UCI tokens. Omit `position`. |
| `FormatException` from `UciMove.Parse` | Use origin + destination coordinates, with an optional lowercase promotion suffix. SAN is unsupported. |
| Incorrect or impossible chess position | Validate the full chess position and legal moves in your application. Syntactic acceptance is not legality verification. |
| `ArgumentException` or `ArgumentOutOfRangeException` from limits | Set positive depth or move time. Check the engine's advertised MultiPV range. |
| "An analysis is already running on this engine." | Await completion, cancellation cleanup or async enumerator disposal before starting another search. |
| `OperationCanceledException` | The caller or consumer cancelled analysis. The wrapper attempts protocol recovery. Do not reuse the instance unless recovery succeeded. |
| `ObjectDisposedException` on a previously failed/disposed engine | Dispose the instance if needed and create a new engine. Do not attempt to restart the same object. |
| `BestMove.Value == "0000"` | Handle a terminal/no-move response as a sentinel, not a legal move. Check your chess state for mate versus stalemate. |
| Fewer variations than requested | Terminal positions, engine output and intermediate snapshots can provide fewer lines. Do not assume a fixed count. |

## Collect useful diagnostics

```csharp
using Stockfish.Uci;
using Stockfish.Uci.Protocol;

StockfishEngine? engine = null;
try
{
    engine = await StockfishEngine.StartAsync(
        new StockfishEngineOptions("/usr/bin/stockfish"));

    var result = await engine.AnalyzeAsync(
        "startpos moves e2e4 e7e5",
        new AnalysisLimits { Depth = 12 });
    Console.WriteLine(result.BestMove.Value);
}
catch (UciProtocolException error)
{
    Console.Error.WriteLine(error.Message);
    Console.Error.WriteLine(error.Line);
    Console.Error.WriteLine(engine?.StandardErrorTail ?? "");
}
finally
{
    if (engine is not null)
    {
        await engine.DisposeAsync();
    }
}
```

For a startup failure, stderr may be available in the exception's `Data["StandardErrorTail"]` when the process was launched and cleanup succeeded. For protocol or I/O failures, the instance may have been aborted; start a new instance for retry after addressing the cause. Use a caller cancellation token or a move-time limit for time-bounded application behavior; setup and cleanup timeouts are separate.

Before opening an issue, record (and redact sensitive paths, credentials and private data from logs):

- Library, runtime/SDK and Stockfish versions;
- OS and CPU architecture;
- Minimal legal position, search limits, reproduction code and exception details;
- Whether a clean run reproduces the problem; relevant stderr and UCI diagnostics.

Submit through the [issue tracker](https://github.com/acidrod/Stockfish.Uci/issues), following the [contributing guide](https://github.com/acidrod/Stockfish.Uci/blob/main/CONTRIBUTING.md).

## Frequently asked questions

**Does installing Stockfish.Uci also install Stockfish?** No. The engine is an independent executable. The package contains only the managed wrapper, documentation, icon and metadata.

**Does the library know which moves are legal?** No. Your chess-state component must enforce the rules and convert notation. The external engine evaluates the supplied position.

**Can I use multiple engines or run concurrent analyses?** You may create separate engine instances, subject to CPU and memory capacity. Only one search is supported per instance; v0.1.1 does not supply a pool.

**Can I set Threads or Hash directly?** Not via a general public option-setting API in v0.1.1. Engine options can be inspected via `Info.Options`; MultiPV is exposed through `AnalysisLimits.MultiPv`.

**Why does my engine give different scores on different runs?** Search limits, engine version, settings, hardware and the state of a reused engine can influence results. Compare runs under controlled conditions and treat evaluations as search-dependent estimates.

**Which platforms have actually been tested?** Consult the [compatibility policy](https://github.com/acidrod/Stockfish.Uci/blob/main/docs/compatibility.md) and the [v0.1.1 release validation links](https://github.com/acidrod/Stockfish.Uci/releases/tag/v0.1.1). Do not infer coverage for other architectures or versions.
