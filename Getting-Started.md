[Documentation home](https://github.com/acidrod/Stockfish.Uci/wiki) · [Architecture](https://github.com/acidrod/Stockfish.Uci/wiki/Architecture) · [Positions and moves](https://github.com/acidrod/Stockfish.Uci/wiki/Chess-Positions-and-Moves)

> This guide describes the released **Stockfish.Uci v0.1.1** API. See the [release](https://github.com/acidrod/Stockfish.Uci/releases/tag/v0.1.1) for validation evidence.

## What you need

- A .NET 10 SDK and a project targeting `net10.0`.
- An independently installed Stockfish executable that runs on your OS and CPU.
- An absolute path to the executable. The NuGet package contains no engine binaries.

Follow the [engine installation guide](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/docs/installing-stockfish.md) for Windows, Linux and macOS. Check the [compatibility policy](https://github.com/acidrod/Stockfish.Uci/blob/main/docs/compatibility.md) before assuming a particular configuration is supported.

## 1. Create a console project

```bash
dotnet new console -n ChessAnalysis --framework net10.0
cd ChessAnalysis
dotnet add package Stockfish.Uci --version 0.1.1
```

## 2. Analyze a position

Replace `Program.cs` with the following complete example. The executable path is passed as a command-line argument, so the same source works across operating systems.

```csharp
using Stockfish.Uci;

if (args.Length != 1)
{
    Console.Error.WriteLine("Usage: dotnet run -- <absolute-path-to-stockfish>");
    return 2;
}

await using var engine = await StockfishEngine.StartAsync(
    new StockfishEngineOptions(args[0]));

Console.WriteLine($"Engine: {engine.Info.Name}");

var result = await engine.AnalyzeAsync(
    "startpos moves e2e4 e7e5",
    new AnalysisLimits { Depth = 12 });

Console.WriteLine($"Best move: {result.BestMove.Value}");

foreach (var variation in result.Variations)
{
    Console.WriteLine($"PV {variation.Index}: {string.Join(' ', variation.Moves)}");
    if (variation.Evaluation is { } score)
    {
        Console.WriteLine($"Score: {score.Kind} {score.Value}");
    }
}

return 0;
```

On Linux, use the actual installed executable path, for example:

```bash
dotnet run -- /usr/bin/stockfish
```

On Windows (PowerShell), substitute your actual executable filename:

```powershell
dotnet run -- 'C:\Tools\Stockfish\stockfish-windows-x86-64.exe'
```

On macOS, pass the installed executable's absolute path, as on Linux. A directory, relative path or package name is not sufficient.

## 3. Understand the request and result

The first argument describes the position after White plays `e4` and Black replies `e5`. The library sends the corresponding UCI position command to Stockfish. `Depth = 12` asks the engine to search to that depth. It does not promise a fixed runtime.

The returned `AnalysisResult` contains `BestMove`, optional `PonderMove`, a list of principal variations, and `Elapsed`. A principal variation is a candidate continuation produced by the engine. Scores and moves depend on engine version, hardware, settings and search limits; no particular best move or score is guaranteed for this opening.

`await using` ensures asynchronous cleanup of the process owned by the engine. Reuse an engine for sequential searches; only one search may be active at a time.

## Next steps

- [Learn the position and move notation with illustrated examples](https://github.com/acidrod/Stockfish.Uci/wiki/Chess-Positions-and-Moves).
- [Understand scores, recommended moves and principal variations](https://github.com/acidrod/Stockfish.Uci/wiki/Understanding-Analysis).
- [Stream updates and request multiple candidate lines](https://github.com/acidrod/Stockfish.Uci/wiki/Streaming-and-MultiPV).
- [Read the API reference](https://github.com/acidrod/Stockfish.Uci/wiki/API-Reference).
- [See the original runnable repository sample](https://github.com/acidrod/Stockfish.Uci/tree/v0.1.1/samples/BasicAnalysis).
