[Documentation home](https://github.com/acidrod/Stockfish.Uci/wiki) · [Getting started](https://github.com/acidrod/Stockfish.Uci/wiki/Getting-Started) · [Troubleshooting](https://github.com/acidrod/Stockfish.Uci/wiki/Troubleshooting)

Reference for the **v0.1.1 public API**. The main types are in the `Stockfish.Uci` namespace. Internal protocol and process classes are implementation details; consult [Architecture](https://github.com/acidrod/Stockfish.Uci/wiki/Architecture) for their roles.

## StockfishEngine

`sealed class StockfishEngine : IAsyncDisposable`

| Member | Return type | Description |
| --- | --- | --- |
| `StartAsync(StockfishEngineOptions options, CancellationToken cancellationToken = default)` | `Task<StockfishEngine>` | Launch the specified executable, complete UCI initialization and expose engine information. |
| `AnalyzeAsync(string position, AnalysisLimits limits, CancellationToken cancellationToken = default)` | `Task<AnalysisResult>` | Analyze a position until the engine returns its best move. |
| `AnalyzeStreamingAsync(string position, AnalysisLimits limits, CancellationToken cancellationToken = default)` | `IAsyncEnumerable<AnalysisUpdate>` | Stream snapshots of the latest principal variations. |
| `Info` | `StockfishEngineInfo` | Engine identity and advertised options, discovered at startup. |
| `StandardErrorTail` | `string` | Most recent engine stderr output (up to 8192 characters). |
| `DisposeAsync()` | `ValueTask` | Stop any active search and clean up the process asynchronously. |

[Source](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/src/Stockfish.Uci/StockfishEngine.cs)

## StockfishEngineOptions

`new StockfishEngineOptions(string executablePath)` requires a nonempty fully qualified path. `StartAsync` checks that the file exists before launching it. Configure the timeouts when constructing the options:

```csharp
var options = new StockfishEngineOptions("/usr/bin/stockfish")
{
    StartupTimeout = TimeSpan.FromSeconds(15),
    StopTimeout = TimeSpan.FromSeconds(5)
};
```

| Property | Type | Default / constraint |
| --- | --- | --- |
| `ExecutablePath` | `string` | Required absolute executable path; get-only. |
| `StartupTimeout` | `TimeSpan` | 10 seconds; used for startup and analysis setup. |
| `StopTimeout` | `TimeSpan` | 5 seconds; used for stop, synchronization recovery and process cleanup stages. |

The timeouts must be between one millisecond and the maximum supported cancellation timer duration. Neither is a total search bound.

[Source](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/src/Stockfish.Uci/StockfishEngineOptions.cs)

## StockfishEngineInfo and UciOption

`StockfishEngineInfo` is a sealed record describing the initialized engine:

| Property | Type |
| --- | --- |
| `Name` | `string` |
| `Author` | `string?` |
| `Options` | `IReadOnlyDictionary<string, UciOption>` |

Each `UciOption` is a sealed record with `Name` (`string`), `Type` (`string`), `DefaultValue` (`string?`), `Minimum` (`string?`), `Maximum` (`string?`) and `Variables` (`IReadOnlyList<string>`). Values are the text advertised by the engine, not strongly typed setting values.

```csharp
Console.WriteLine(engine.Info.Name);
foreach (var option in engine.Info.Options.Values)
{
    Console.WriteLine($"{option.Name}: {option.Type} (default: {option.DefaultValue})");
}
```

The option dictionary is for discovery. There is no general public API for changing engine settings in v0.1.1. MultiPV is configured through `AnalysisLimits`.

[Engine info source](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/src/Stockfish.Uci/StockfishEngineInfo.cs) · [Option source](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/src/Stockfish.Uci/UciOption.cs)

## AnalysisLimits

A sealed record with init-only properties. At least one of `Depth` or `MoveTime` is required. Both can be specified.

| Property | Type | Default / constraint |
| --- | --- | --- |
| `Depth` | `int?` | `null`; if set, must be positive. |
| `MoveTime` | `TimeSpan?` | `null`; if set, must be positive. Sent as whole milliseconds rounded up. |
| `MultiPv` | `int` | `1`; at least one and within the advertised engine range. |
| `Validate()` | `void` | Validates the local bounds; the engine-specific MultiPV support is checked when analysis starts. |

[Source](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/src/Stockfish.Uci/Models/AnalysisLimits.cs)

## AnalysisResult and AnalysisUpdate

| `AnalysisResult` property | Type | Description |
| --- | --- | --- |
| `BestMove` | `UciMove` | Best move sent by the engine (`0000` for a normalized no-move response). |
| `PonderMove` | `UciMove?` | Optional anticipated reply. |
| `Variations` | `IReadOnlyList<PrincipalVariation>` | Latest reported variations ordered by index; may be empty. |
| `Elapsed` | `TimeSpan` | Library-measured search duration after setup. |

`AnalysisUpdate` has one property, `Variations` (`IReadOnlyList<PrincipalVariation>`): the most recent snapshot during streaming. It does not contain a final best or ponder move.

[Result source](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/src/Stockfish.Uci/Models/AnalysisResult.cs) · [Update source](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/src/Stockfish.Uci/Models/AnalysisUpdate.cs)

## PrincipalVariation

A sealed record representing an engine-reported candidate line. Optional metadata stays nullable when not supplied.

| Property | Type |
| --- | --- |
| `Index` | `int` |
| `Evaluation` | `Evaluation?` |
| `Depth` | `int?` |
| `SelectiveDepth` | `int?` |
| `Nodes` | `long?` |
| `NodesPerSecond` | `long?` |
| `Elapsed` | `TimeSpan?` |
| `Moves` | `IReadOnlyList<UciMove>` |

[Source](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/src/Stockfish.Uci/Models/PrincipalVariation.cs)

## Evaluation and EvaluationKind

`Evaluation` is a sealed record with `Kind` (`EvaluationKind`) and `Value` (`int`). `EvaluationKind` has exactly two members: `Centipawns` and `Mate`. The signed value is preserved as reported by the engine; the wrapper does not normalize it to a fixed color's perspective. See [Understanding analysis](https://github.com/acidrod/Stockfish.Uci/wiki/Understanding-Analysis).

[Evaluation source](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/src/Stockfish.Uci/Models/Evaluation.cs) · [Kind source](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/src/Stockfish.Uci/Models/EvaluationKind.cs)

## UciMove

`UciMove.Parse(string value)` returns an immutable typed move. `Value` (`string`) exposes the original token; `ToString()` returns it. A malformed token throws `FormatException`, and a null argument throws `ArgumentNullException`.

Accepted token structure: origin file/rank, destination file/rank, optional lowercase promotion suffix `q`, `r`, `b`, `n`; or the sentinel `0000`. The parser validates syntax, **not chess legality**. Use your own chess-state component to interpret and apply the move.

[Source](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/src/Stockfish.Uci/Models/UciMove.cs) · [Illustrated move guide](https://github.com/acidrod/Stockfish.Uci/wiki/Chess-Positions-and-Moves)

## UciProtocolException

Public exception in the `Stockfish.Uci.Protocol` namespace. Indicates a protocol problem (for example, a malformed response or an engine output stream that ended before the expected acknowledgement). `Line` (`string?`) may contain the offending line.

[Source](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/src/Stockfish.Uci/Protocol/UciProtocolException.cs)

## Constraints and error handling

- One in-flight search per engine instance; parallel work requires separate instances and consumer-managed resource policies.
- Only supported UCI fields are parsed; not every engine-specific statistic is exposed.
- Automatic restart, general option mutation, typed FEN validation, engine pooling and richer observability are future work, not part of v0.1.1. See the [roadmap](https://github.com/acidrod/Stockfish.Uci/wiki/Roadmap).
- See [Troubleshooting](https://github.com/acidrod/Stockfish.Uci/wiki/Troubleshooting) for startup, request and recovery failures.
