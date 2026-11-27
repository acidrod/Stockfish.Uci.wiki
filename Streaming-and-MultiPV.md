[Documentation home](https://github.com/acidrod/Stockfish.Uci/wiki) · [Understanding analysis](https://github.com/acidrod/Stockfish.Uci/wiki/Understanding-Analysis) · [API reference](https://github.com/acidrod/Stockfish.Uci/wiki/API-Reference)

## Choose the right analysis method

| Method | When to use it | Returns |
| --- | --- | --- |
| `AnalyzeAsync` | You need the final recommended move and analysis lines. | `Task<AnalysisResult>` |
| `AnalyzeStreamingAsync` | You want to display progress as the engine searches. | `IAsyncEnumerable<AnalysisUpdate>` |

Both methods accept the same position string, `AnalysisLimits` and optional `CancellationToken`. They share the same internal search pipeline. A single `StockfishEngine` supports only one active search.

## 1. Search boundaries

Provide at least one positive bound:

```csharp
// Search to a specified depth.
var depthLimits = new AnalysisLimits { Depth = 18 };

// Give the engine a time limit for this search.
var timedLimits = new AnalysisLimits
{
    MoveTime = TimeSpan.FromSeconds(2)
};

// Send both bounds to the engine.
var combinedLimits = new AnalysisLimits
{
    Depth = 18,
    MoveTime = TimeSpan.FromSeconds(2),
    MultiPv = 3
};
```

The engine interprets the `go` command; a move-time limit is not an absolute guarantee of the application's total elapsed time. Always use caller cancellation if you need to enforce an application-level deadline.

## 2. MultiPV: compare candidate lines

MultiPV requests up to several principal variations from the same root position. Each line has its own moves, depth and evaluation (when reported). Requesting more lines can reduce the search achieved per line within a fixed time budget.

```csharp
var result = await engine.AnalyzeAsync(
    "startpos moves e2e4 e7e5",
    new AnalysisLimits { Depth = 16, MultiPv = 3 });

foreach (var pv in result.Variations)
{
    Console.WriteLine($"PV {pv.Index}: {string.Join(' ', pv.Moves)}");
}
```

The engine must advertise a `MultiPV` spin option for requests greater than one. Requests outside its advertised range are rejected. If that option is present, the wrapper sets it for each search, defaulting back to `1` when no different value is specified. You do not need to send a raw `setoption` command.

```mermaid
flowchart TD
    P["Analyzed position after 1. e4 e5"] --> A["PV 1 — candidate continuation"]
    P --> B["PV 2 — alternative continuation"]
    P --> C["PV 3 — alternative continuation"]
    A --> A1["Example: g1f3 b8c6"]
    B --> B1["Example: f1c4 g8f6"]
    C --> C1["Example: d2d4 e5d4"]
```

The three branches are illustrative legal continuations, not Stockfish output or a claim about their ranking. The engine's actual output depends on the search.

## 3. Show updates as the engine searches

```csharp
using var deadline = new CancellationTokenSource(TimeSpan.FromSeconds(10));

try
{
    await foreach (var update in engine.AnalyzeStreamingAsync(
        "startpos moves e2e4 e7e5",
        new AnalysisLimits { Depth = 25, MultiPv = 3 },
        deadline.Token))
    {
        foreach (var pv in update.Variations)
        {
            Console.WriteLine($"PV {pv.Index} at depth {pv.Depth}: " +
                string.Join(' ', pv.Moves));
        }
    }
}
catch (OperationCanceledException) when (deadline.IsCancellationRequested)
{
    Console.WriteLine("Analysis cancelled by the caller.");
}
```

Each `AnalysisUpdate` is a snapshot of the latest reported variations ordered by index. Early snapshots may contain fewer lines than requested and may contain mixed depths. Treat a snapshot as the current presentation state rather than appending every variation into a permanent list. Updates contain no `BestMove` or `PonderMove` field; use `AnalyzeAsync` when the final best move is needed.

```mermaid
sequenceDiagram
    participant App as Consumer UI
    participant Lib as Analysis stream
    participant SF as Stockfish
    App->>Lib: AnalyzeStreamingAsync
    Lib->>SF: position ..., then go ...
    loop Engine reports progress
        SF-->>Lib: info ...
        Lib-->>App: AnalysisUpdate snapshot
    end
    alt Search completes
        SF-->>Lib: bestmove ...
        Lib-->>App: Stream completes
    else Cancel or break
        Lib->>SF: stop
        SF-->>Lib: bestmove ... (if synchronized)
        Note over Lib: Reusable only after successful recovery
    end
```

## 4. Stop early and reuse the engine

Breaking out of `await foreach` disposes the async enumerator. The wrapper attempts to stop the active search and drain the final response before releasing it. Await that cleanup before starting another analysis.

```csharp
await foreach (var update in engine.AnalyzeStreamingAsync(
    "startpos", new AnalysisLimits { Depth = 40 }))
{
    Console.WriteLine($"Received {update.Variations.Count} candidate line(s).");
    break; // Demonstrates stopping after the first reported snapshot.
}

// Safe to request another search after the previous enumerator has cleaned up,
// provided synchronization succeeded and the engine is still usable.
var next = await engine.AnalyzeAsync("startpos",
    new AnalysisLimits { Depth = 8 });
```

The wrapper has bounded setup and stop operations. If an engine cannot be synchronized or suffers a protocol/I/O failure, it may become unusable. Dispose it and create a new engine instead of assuming every cancellation can be recovered. See [Troubleshooting](https://github.com/acidrod/Stockfish.Uci/wiki/Troubleshooting).

For verification, see the [integration tests for early termination, repeated searches and cancellation](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/tests/Stockfish.Uci.IntegrationTests/Stockfish18IntegrationTests.cs).
