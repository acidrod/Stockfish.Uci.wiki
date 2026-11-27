[Documentation home](https://github.com/acidrod/Stockfish.Uci/wiki) · [Getting started](https://github.com/acidrod/Stockfish.Uci/wiki/Getting-Started) · [Understanding analysis](https://github.com/acidrod/Stockfish.Uci/wiki/Understanding-Analysis)

The engine does not communicate using pictures of a chessboard. It uses compact text: a position and a sequence of moves. Stockfish.Uci gives you the typed result, while your application's chess logic can turn it into a graphical board, legal move or human-readable notation.

## 1. Read a UCI move

Files are the columns `a`–`h`; ranks are the rows `1`–`8`. A normal UCI move is **origin square + destination square**. Promotion adds a fifth character.

| What a player writes (SAN) | UCI value | Meaning |
| --- | --- | --- |
| `e4` | `e2e4` | Pawn from e2 to e4. |
| `Nf3` | `g1f3` | Knight from g1 to f3, given that position. |
| `O-O` | `e1g1` | White kingside castling in standard chess, when legal. |
| `e8=Q+` | `e7e8q` | Pawn promotes to a queen and gives check in the example below. |
| No legal move | `0000` | Null-move sentinel, not a move to play. |

SAN means Standard Algebraic Notation. It depends on the full board state (captures, disambiguation, check and mate). Stockfish.Uci v0.1.1 does not convert UCI to SAN or validate move legality. Use a separate chess-rules component for those tasks.

### Example A — advancing a pawn

![Two boards showing the white pawn moving from e2 to e4, with the origin and destination highlighted](https://github.com/user-attachments/assets/c2936a96-0e20-4b05-b4ae-e410dc62c825)

```csharp
using Stockfish.Uci;

var move = UciMove.Parse("e2e4");
Console.WriteLine(move.Value); // e2e4
```

To ask the engine to analyze the position **after** that move, use the move history:

```csharp
// engine is an initialized StockfishEngine.
var result = await engine.AnalyzeAsync(
    "startpos moves e2e4",
    new AnalysisLimits { Depth = 12 });
```

The position is now Black to move. The returned `BestMove` is Black's recommended reply, not the move that was passed as input.

### Example B — a knight move after 1. e4 e5

![Before and after board showing the white knight moving from g1 to f3 after e4 e5](https://github.com/user-attachments/assets/56adb1db-0154-4845-aa0f-df3e690d0bdc)

```csharp
var move = UciMove.Parse("g1f3");
var result = await engine.AnalyzeAsync(
    "startpos moves e2e4 e7e5 g1f3",
    new AnalysisLimits { Depth = 12 });
```

Each token applies to the position produced by the previous move, alternating sides. Here `e2e4 e7e5 g1f3` corresponds to `1. e4 e5 2. Nf3` in SAN. These are example input moves, not claimed engine recommendations.

## 2. FEN: analyze an arbitrary position

FEN (Forsyth–Edwards Notation) describes the current board state directly, without reconstructing every prior move. For example:

```text
7k/4P3/8/8/8/8/8/K7 w - - 0 1
```

| FEN field | Example | Meaning |
| --- | --- | --- |
| Piece placement | `7k/4P3/8/8/8/8/8/K7` | Eight ranks from 8 to 1; uppercase White, lowercase Black, digits count empty squares. |
| Active color | `w` | White to move (`b` means Black). |
| Castling rights | `-` | No castling rights. |
| En passant target | `-` | None. |
| Halfmove clock | `0` | Halfmoves since the last pawn move or capture. |
| Fullmove number | `1` | Starts at one and increases after Black's move. |

### Example C — promotion

![Two boards showing the white pawn on e7 advancing to e8 and becoming a queen, checking the black king on h8](https://github.com/user-attachments/assets/042eb300-2f1d-4de9-9214-cd0e0615c1c9)

```csharp
const string position = "fen 7k/4P3/8/8/8/8/8/K7 w - - 0 1";
var result = await engine.AnalyzeAsync(position,
    new AnalysisLimits { Depth = 12 });

var promotion = UciMove.Parse("e7e8q");
Console.WriteLine(promotion.Value); // e7e8q
```

The suffix `q` means queen; `r`, `b` and `n` mean rook, bishop and knight. The diagram illustrates a legal promotion, not a guarantee that the engine selects it under every search configuration. To analyze the position after the promotion, append ` moves e7e8q` to the input position string.

The v0.1.1 library checks that six FEN fields are present and validates the optional move token syntax. It does **not** check the full FEN semantics, board legality or the legality of the moves. Validate them before analysis; invalid chess positions can cause engine failures.

## 3. Handle a position with no legal move

![Black king on f3 and queen on g2 checkmating the white king on h1. The library returns 0000.](https://github.com/user-attachments/assets/8951cb87-3995-46c3-816d-d0ed817bd58e)

```csharp
var result = await engine.AnalyzeAsync(
    "fen 8/8/8/8/8/5k2/6q1/7K w - - 0 1",
    new AnalysisLimits { Depth = 1 });

if (result.BestMove.Value == "0000")
{
    Console.WriteLine("No legal move returned by the engine.");
}
```

Stockfish can return `bestmove (none)` in positions without legal moves; the wrapper normalizes it to `0000`. This exact example is covered by the [Stockfish 18 integration test](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/tests/Stockfish.Uci.IntegrationTests/Stockfish18IntegrationTests.cs). Use your chess state to distinguish checkmate from stalemate; the sentinel alone does not identify why there is no move.

## 4. Request format at a glance

```text
startpos
startpos moves e2e4 e7e5 g1f3
fen 7k/4P3/8/8/8/8/8/K7 w - - 0 1
fen 7k/4P3/8/8/8/8/8/K7 w - - 0 1 moves e7e8q
```

Pass these strings without the UCI `position` keyword: the wrapper adds it. Do not pass SAN (`e4`, `Nf3`) or an arbitrary command string where a UCI position is expected.

See [`UciMove`](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/src/Stockfish.Uci/Models/UciMove.cs) and the [position builder](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/src/Stockfish.Uci/Protocol/UciPositionCommandBuilder.cs) for the current supported syntax.
