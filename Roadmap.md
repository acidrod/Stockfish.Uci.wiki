[← Documentation home](https://github.com/acidrod/Stockfish.Uci/wiki)

# Project roadmap

**Current release:** [v0.1.1](https://github.com/acidrod/Stockfish.Uci/releases/tag/v0.1.1) · [NuGet](https://www.nuget.org/packages/Stockfish.Uci/0.1.1)

Stockfish.Uci aims to provide a strongly typed, asynchronous and reliable .NET API for communicating with an external Stockfish/UCI chess engine.

> This roadmap describes the project's current direction. Version targets, scope and priorities are subject to change. No delivery dates or future compatibility guarantees are implied.

## ✅ Released

| Version | Milestone | Highlights |
| --- | --- | --- |
| [0.1.0](https://github.com/acidrod/Stockfish.Uci/releases/tag/v0.1.0) | Initial release | External engine lifecycle; typed UCI API; bounded and streaming analysis; MultiPV; cancellation; cross-platform test and verified release workflows. |
| [0.1.1](https://github.com/acidrod/Stockfish.Uci/releases/tag/v0.1.1) | Documentation and packaging | Package icon, compatibility policy, release-specific validation evidence and versioned NuGet release notes. No public API or engine behavior changes. |

## 🟢 Completed

- Published the [documentation wiki](https://github.com/acidrod/Stockfish.Uci/wiki), including architecture diagrams, API reference, usage guides and illustrated chess examples. Documentation maintenance continues alongside each release.

## 🔵 Next
- **0.2.0 — .NET compatibility:** validate consumption by applications targeting .NET 10 and .NET 11 while retaining a single `net10.0` library target.

## 🟡 Planned milestones

| Target | Focus | Intended outcome |
| --- | --- | --- |
| 0.3.0 | Evaluations and UCI metadata | Refine typed evaluation results and expose richer, structured UCI analysis metadata. |
| 0.4.0 | Typed positions | Introduce typed FEN representation and validation for clearer position handling. |
| 0.5.0 | Engine configuration and recovery | Provide safer configuration changes and controlled engine restart behavior. |
| 0.6.0 | Engine pooling | Support reusable engine instances with explicit ownership, concurrency and resource management. |
| 0.7.0 | Observability | Provide standard .NET diagnostics and metrics for analysis and engine operations. |
| 0.8.0 | [PGN game import](https://github.com/acidrod/Stockfish.Uci/issues/18) | Load standard chess game files, preserve metadata and starting positions, convert SAN moves to typed UCI moves and analyze recorded positions. Builds on typed positions. |
| 1.0.0 | Stable public API | Consolidate the public API, documentation, compatibility expectations and release validation before declaring a stable major version. |

All listed milestones are planned, not claims about currently available functionality. Check the [released versions](https://github.com/acidrod/Stockfish.Uci/releases) and [compatibility policy](https://github.com/acidrod/Stockfish.Uci/blob/main/docs/compatibility.md) for verified capabilities.

## Project boundaries

- The NuGet package contains managed .NET code only. Stockfish executable installation and licensing remain the consumer's responsibility.
- Platform and engine compatibility claims are based on documented validation evidence.
- Public API changes, engine behavior and packaging changes must be tested before release.

## Follow the development

- [Issues](https://github.com/acidrod/Stockfish.Uci/issues): work items, bug reports and feature requests.
- [Releases](https://github.com/acidrod/Stockfish.Uci/releases): published versions and their validation evidence.
- [Changelog](https://github.com/acidrod/Stockfish.Uci/blob/main/CHANGELOG.md): version-specific changes.
- [Contributing guide](https://github.com/acidrod/Stockfish.Uci/blob/main/CONTRIBUTING.md): how to propose and validate contributions.

The issue tracker is the source of truth for individual work items. New suggestions are welcome, but are not commitments until accepted and reflected in the roadmap.
