[Documentation home](https://github.com/acidrod/Stockfish.Uci/wiki) · [Positions and moves](https://github.com/acidrod/Stockfish.Uci/wiki/Chess-Positions-and-Moves) · [Streaming and MultiPV](https://github.com/acidrod/Stockfish.Uci/wiki/Streaming-and-MultiPV)

## 1. From engine message to typed result

A search sends `info` lines describing candidate continuations and eventually a `bestmove` line. The wrapper parses supported fields and returns a final `AnalysisResult`.

```mermaid
flowchart LR
    A["UCI info line<br/>depth, multipv, score, pv"] --> B["UciInfoParser"]
    B --> C["PrincipalVariation<br/>Index, Depth, Evaluation, Moves"]
    C --> D["Latest snapshot by PV index"]
    E["UCI bestmove line"] --> F["BestMove / PonderMove"]
    D --> G["AnalysisResult"]
    F --> G
```

Consider these representative UCI lines, taken from the library's [analysis-session unit test](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/tests/Stockfish.Uci.UnitTests/Protocol/UciAnalysisSessionTests.cs). They are **scripted test data**, not a prediction of real Stockfish's evaluation.

```text
info depth 1 multipv 2 score cp 13 pv d2d4
info depth 1 multipv 1 score cp 15 pv e2e4
info depth 2 multipv 1 score cp 20 pv e2e4 e7e5
bestmove e2e4 ponder e7e5
```

The final typed values are:

| Field | Result |
| --- | --- |
| `BestMove.Value` | `e2e4` |
| `PonderMove?.Value` | `e7e5` |
| `Variations[0].Index` | `1` |
| `Variations[0].Depth` | `2` |
| `Variations[0].Evaluation` | `Centipawns`, `20` |
| `Variations[0].Moves` | `e2e4`, `e7e5` |
| `Variations[1].Index` | `2` |
| `Variations[1].Depth` | `1` |
| `Variations[1].Evaluation` | `Centipawns`, `13` |
| `Variations[1].Moves` | `d2d4` |

Notice that PV 1 is updated when a newer line with the same index arrives, while PV 2 retains its most recent reported result. This means variations can have different depths. They are sorted by index, not re-ranked by the wrapper.

## 2. Reading the result in C#

```csharp
var result = await engine.AnalyzeAsync(
    "startpos",
    new AnalysisLimits { Depth = 12, MultiPv = 2 });

Console.WriteLine($"Best: {result.BestMove.Value}");
Console.WriteLine($"Elapsed: {result.Elapsed.TotalMilliseconds:F0} ms");

if (result.PonderMove is { } ponder)
{
    Console.WriteLine($"Expected reply: {ponder.Value}");
}

foreach (var pv in result.Variations)
{
    Console.WriteLine($"Line {pv.Index} | depth: {pv.Depth}");
    Console.WriteLine(string.Join(' ', pv.Moves));
    if (pv.Evaluation is { } score)
    {
        Console.WriteLine(score.Kind switch
        {
            EvaluationKind.Centipawns => $"{score.Value / 100.0:+0.00;-0.00;0.00}",
            EvaluationKind.Mate => $"Mate {score.Value:+0;-0;0}",
            _ => $"{score.Kind} {score.Value}"
        });
    }
}
```

## 3. Centipawns, mate and perspective

| UCI example | `Evaluation.Kind` | `Value` | How to read it |
| --- | --- | ---: | --- |
| `score cp 80` | `Centipawns` | 80 | Positive evaluation (+0.80 in conventional display units). |
| `score cp -35` | `Centipawns` | -35 | Negative evaluation (-0.35). |
| `score mate 3` | `Mate` | 3 | Engine reports a forced mate in three moves for the side represented by the positive score. |
| `score mate -2` | `Mate` | -2 | Engine reports a forced mate against that side in two moves. |

Do not treat a centipawn score as a literal material count or a win probability. Modern Stockfish normalizes evaluation; consult the [Stockfish explanation of score normalization](https://official-stockfish.github.io/docs/stockfish-wiki/Useful-data.html).

For Stockfish's UCI search, the score is from the perspective of the side to move in the root position. A positive value favors that side. The wrapper preserves the signed value; it does not convert to White's perspective. If your UI always shows White's advantage, negate the signed value for Black-to-move positions, using the active color from your own chess state. Keep mate scores separate from centipawns. The library does not expose WDL probabilities or score-bound flags in this version; do not interpret every received score as an exact final value.

## 4. What to display

| Property | Use in your application |
| --- | --- |
| `BestMove` | Candidate move to highlight (handle `0000` separately). |
| `PonderMove` | Optional anticipated reply; not a move that has been played. |
| `PrincipalVariation.Moves` | Candidate future line; replay each move relative to the analyzed position in your chess-state component. |
| `Depth`, `SelectiveDepth` | Optional search metadata reported by the engine. |
| `Nodes`, `NodesPerSecond`, `Elapsed` | Optional engine-reported progress and timing metadata. |
| `AnalysisResult.Elapsed` | Wrapper-measured search elapsed time after setup, distinct from engine-reported variation timing. |

Some fields are nullable or absent. A terminal result may contain no variations. Avoid assuming that a requested number of candidate lines will always be available, or that all engines report every statistic.

## Next steps

Use [streaming and MultiPV](https://github.com/acidrod/Stockfish.Uci/wiki/Streaming-and-MultiPV) to update your analysis UI during a search. See the [API reference](https://github.com/acidrod/Stockfish.Uci/wiki/API-Reference) for property types.
