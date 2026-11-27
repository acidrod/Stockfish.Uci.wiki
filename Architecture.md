[Documentation home](https://github.com/acidrod/Stockfish.Uci/wiki) · [Getting started](https://github.com/acidrod/Stockfish.Uci/wiki/Getting-Started) · [API reference](https://github.com/acidrod/Stockfish.Uci/wiki/API-Reference)

> Architecture of the released v0.1.1 library. Internal component names explain the implementation; they are not public extension points or compatibility guarantees.

## 1. System context

Stockfish.Uci is a managed wrapper around a separate UCI-speaking process. Your application owns chess-domain concerns such as legal moves, player turns, notation and the user interface. The external executable searches the position and evaluates candidate moves. The wrapper translates between the asynchronous C# API and line-oriented UCI commands and responses.

```mermaid
flowchart LR
    A["Consumer .NET 10 application<br/>UI, game state, chess rules"]
    subgraph M["Stockfish.Uci — managed NuGet package"]
        E["StockfishEngine<br/>Public asynchronous API"]
        S["UciSession<br/>Startup handshake"]
        R["UciAnalysisSession<br/>Search and lifecycle"]
        P["UciInfoParser<br/>Typed results"]
        T["UciProcessTransport<br/>Process and streams"]
        E --> S
        E --> R
        R --> P
        S --> T
        R --> T
    end
    F["External Stockfish executable<br/>Chess search and evaluation"]
    A -->|"C# calls"| E
    E -->|"Typed results / updates"| A
    T -->|"stdin: UCI commands"| F
    F -->|"stdout: UCI responses"| T
    F -.->|"stderr: diagnostics"| T
```

| Component | Responsibility |
| --- | --- |
| `StockfishEngine` | Public API, engine information and process ownership. |
| `UciSession` | Send `uci`, discover identity/options, wait for `uciok`, then synchronize with `isready` / `readyok`. |
| `UciAnalysisSession` | Validate requests, configure MultiPV, send position/search commands, aggregate variations and handle cancellation. |
| `UciInfoParser` | Convert supported UCI response fields to `UciMove`, `Evaluation` and `PrincipalVariation`. |
| `UciProcessTransport` | Launch the specified process without a shell, redirect standard streams, drain stderr, and close or terminate the process. |

## 2. Startup and bounded analysis

For an engine advertising a valid MultiPV option, this is the simplified sequence for a two-line analysis of the position after `1. e4 e5`. The comments show representative protocol messages, not a captured engine transcript. The library issues `setoption` for each search on engines advertising MultiPV, including resetting it to one for an ordinary single-line search.

```mermaid
sequenceDiagram
    participant App as Consumer app
    participant Lib as Stockfish.Uci
    participant SF as External Stockfish
    App->>Lib: StartAsync(options)
    Lib->>SF: start process, then uci
    SF-->>Lib: id name, id author, option, uciok
    Lib->>SF: isready
    SF-->>Lib: readyok
    Lib-->>App: StockfishEngine and Info
    App->>Lib: AnalyzeAsync(position, limits)
    Lib->>SF: setoption name MultiPV value 2
    Lib->>SF: isready
    SF-->>Lib: readyok
    Lib->>SF: position startpos moves e2e4 e7e5
    Lib->>SF: go depth 12
    loop Until bestmove
        SF-->>Lib: info depth ... multipv ... score ... pv ...
        Note over Lib: Parse and retain latest variation per index
    end
    SF-->>Lib: bestmove ... ponder ...
    Lib-->>App: AnalysisResult
    App->>Lib: DisposeAsync()
    Lib->>SF: quit
```

`AnalyzeAsync` and `AnalyzeStreamingAsync` use the same analysis pipeline. The first waits for the final aggregate and best move; the second exposes snapshots during the search.

## 3. Lifecycle and cancellation

```mermaid
flowchart TD
    A["StartAsync"] --> B{"Handshake complete?"}
    B -->|Yes| C["Ready"]
    B -->|No| F["Cleanup; startup fails"]
    C -->|"Analyze or stream"| D["One active search"]
    D -->|"bestmove"| C
    D -->|"Cancel or stop enumeration"| E["Send stop; drain until bestmove"]
    E -->|"Synchronized"| C
    E -->|"Stop/drain failed"| F2["Abort process; engine unusable"]
    D -->|"I/O or protocol failure"| F2
    C -->|"DisposeAsync"| G["Quit; bounded cleanup"]
    D -->|"DisposeAsync"| G2["Stop active search; cleanup"]
```

A caller can cancel an in-progress search. The wrapper attempts to stop and recover the protocol boundary before permitting reuse. If setup is already in progress, recovery may instead wait for the outstanding `readyok`. When synchronization cannot be recovered, the wrapper aborts the process and marks the engine unusable. Dispose the failed instance and start a fresh one; automatic restart and engine pooling are not implemented in v0.1.1.

The startup timeout defaults to 10 seconds; the stop timeout defaults to 5 seconds. Neither is a general search-duration limit. Use `AnalysisLimits.MoveTime`, `Depth`, and/or caller cancellation as appropriate.

## 4. Where chess logic belongs

| Consumer application | Stockfish.Uci | External engine |
| --- | --- | --- |
| Legal move checking; FEN/SAN generation; board UI and move application | Validate position argument structure and UCI move token syntax; convert supported responses to typed values | Search and evaluate positions; produce UCI candidate lines and best move |
| Choose and install executable; select safe resource policy | Start and own the specified executable; manage its protocol lifecycle | Perform chess analysis using engine-specific algorithms and settings |

Stockfish.Uci does not implement a chessboard, chess rules, PGN parsing, SAN conversion, automatic executable updates or engine downloads. Do not pass untrusted executable paths or unchecked chess positions to an engine. A syntactically valid UCI token is not necessarily a legal move in a particular position.

## Source and further reading

- [Public facade](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/src/Stockfish.Uci/StockfishEngine.cs), [analysis session](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/src/Stockfish.Uci/Protocol/UciAnalysisSession.cs), [process transport](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/src/Stockfish.Uci/Protocol/UciProcessTransport.cs), and [parser](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/src/Stockfish.Uci/Protocol/UciInfoParser.cs).
- [Real-engine integration tests](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/tests/Stockfish.Uci.IntegrationTests/Stockfish18IntegrationTests.cs).
- [Stockfish developer documentation](https://official-stockfish.github.io/docs/stockfish-wiki/Developers.html).
