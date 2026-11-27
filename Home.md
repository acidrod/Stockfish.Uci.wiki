# Stockfish.Uci Documentation

[![NuGet](https://img.shields.io/nuget/v/Stockfish.Uci?label=NuGet)](https://www.nuget.org/packages/Stockfish.Uci)
[![Managed CI](https://github.com/acidrod/Stockfish.Uci/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/acidrod/Stockfish.Uci/actions/workflows/ci.yml)
[![Stockfish integration](https://github.com/acidrod/Stockfish.Uci/actions/workflows/integration.yml/badge.svg?branch=main)](https://github.com/acidrod/Stockfish.Uci/actions/workflows/integration.yml)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](https://github.com/acidrod/Stockfish.Uci/blob/main/LICENSE)

Stockfish.Uci is a strongly typed, asynchronous .NET client for the Universal Chess Interface (UCI), designed for chess analysis with a separately installed Stockfish executable. These guides describe the **v0.1.1** public API.

```mermaid
flowchart LR
    A["Your .NET application<br/>Board, rules, UI"] -->|"C# API"| B["Stockfish.Uci<br/>UCI wrapper"]
    B -->|"UCI commands"| C["External Stockfish executable<br/>Chess analysis"]
    C -->|"Engine responses"| B
    B -->|"Typed moves and evaluation"| A
```

## Learn by doing

| Section | What you will learn |
| --- | --- |
| [Getting started](https://github.com/acidrod/Stockfish.Uci/wiki/Getting-Started) | Install the package and run your first complete C# analysis example. |
| [Installing Stockfish](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/docs/installing-stockfish.md) | Install a compatible engine executable for your operating system. |
| [Architecture](https://github.com/acidrod/Stockfish.Uci/wiki/Architecture) | Understand the managed wrapper, process boundary, UCI handshake and lifecycle through diagrams. |
| [Chess positions and moves](https://github.com/acidrod/Stockfish.Uci/wiki/Chess-Positions-and-Moves) | Read UCI move notation, FEN, promotion and terminal positions with annotated chessboard illustrations. |
| [Understanding analysis](https://github.com/acidrod/Stockfish.Uci/wiki/Understanding-Analysis) | Map actual UCI test messages to C# objects; read best moves, evaluations, mate and principal variations. |
| [Streaming and MultiPV](https://github.com/acidrod/Stockfish.Uci/wiki/Streaming-and-MultiPV) | Display live analysis snapshots, compare candidate lines and safely stop searches. |
| [API reference](https://github.com/acidrod/Stockfish.Uci/wiki/API-Reference) | Find methods, model properties, types and current constraints. |
| [Troubleshooting and FAQ](https://github.com/acidrod/Stockfish.Uci/wiki/Troubleshooting) | Diagnose common installation, protocol and analysis failures. |

## The project

| Section | Description |
| --- | --- |
| [Roadmap](https://github.com/acidrod/Stockfish.Uci/wiki/Roadmap) | Project direction, released milestones and planned improvements. |
| [Platform compatibility](https://github.com/acidrod/Stockfish.Uci/blob/main/docs/compatibility.md) | Tested configurations, framework target and release-specific evidence. |
| [Contributing](https://github.com/acidrod/Stockfish.Uci/blob/main/CONTRIBUTING.md) | How to contribute and validate changes. |
| [Release procedure](https://github.com/acidrod/Stockfish.Uci/blob/main/docs/releasing.md) | Verified build, GitHub releases and authorized NuGet publication. |
| [Release history](https://github.com/acidrod/Stockfish.Uci/releases) | Published versions, release notes and validation evidence. |

## Project resources

- [Source repository](https://github.com/acidrod/Stockfish.Uci)
- [NuGet package](https://www.nuget.org/packages/Stockfish.Uci)
- [Changelog](https://github.com/acidrod/Stockfish.Uci/blob/main/CHANGELOG.md)
- [Issues and feature requests](https://github.com/acidrod/Stockfish.Uci/issues)
- [Security policy](https://github.com/acidrod/Stockfish.Uci/blob/main/SECURITY.md)

> Stockfish.Uci contains managed .NET code only. It does not bundle, download or manage Stockfish executables. The consuming application is responsible for chess rules, board presentation and engine installation. This is an independent project, not affiliated with or endorsed by the Stockfish project.
