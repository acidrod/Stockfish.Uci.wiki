[![NuGet](https://img.shields.io/nuget/v/Stockfish.Uci?label=NuGet)](https://www.nuget.org/packages/Stockfish.Uci)
[![Managed CI](https://github.com/acidrod/Stockfish.Uci/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/acidrod/Stockfish.Uci/actions/workflows/ci.yml)
[![Stockfish integration](https://github.com/acidrod/Stockfish.Uci/actions/workflows/integration.yml/badge.svg?branch=main)](https://github.com/acidrod/Stockfish.Uci/actions/workflows/integration.yml)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](https://github.com/acidrod/Stockfish.Uci/blob/main/LICENSE)

**Stockfish.Uci** connects your .NET application to the Stockfish chess engine through the Universal Chess Interface (UCI). Its asynchronous, strongly typed C# API handles engine communication and analysis results.

![Architecture overview: your .NET application communicates with Stockfish.Uci through C#; the library exchanges UCI commands and output with the external Stockfish process.](https://github.com/user-attachments/assets/3a56e792-7b28-4247-a2e6-a54885171772)

## Get started

Install the library in a .NET 10 project:

```bash
dotnet add package Stockfish.Uci --version 0.1.1
```

Install Stockfish separately, then follow the [Getting started](https://github.com/acidrod/Stockfish.Uci/wiki/Getting-Started) guide to run your first analysis. See [engine installation instructions](https://github.com/acidrod/Stockfish.Uci/blob/v0.1.1/docs/installing-stockfish.md) for Windows, Linux and macOS.

## Learn by doing

- [Chess positions and moves](https://github.com/acidrod/Stockfish.Uci/wiki/Chess-Positions-and-Moves) — illustrated positions, FEN, moves and promotions.
- [Understanding analysis](https://github.com/acidrod/Stockfish.Uci/wiki/Understanding-Analysis) — read evaluations, best moves and principal variations.
- [Streaming and MultiPV](https://github.com/acidrod/Stockfish.Uci/wiki/Streaming-and-MultiPV) — display live analysis and compare candidate lines.

## Developer guide

- [Architecture](https://github.com/acidrod/Stockfish.Uci/wiki/Architecture) — engine process, protocol handshake and lifecycle.
- [API reference](https://github.com/acidrod/Stockfish.Uci/wiki/API-Reference) — public methods and types.
- [Troubleshooting and FAQ](https://github.com/acidrod/Stockfish.Uci/wiki/Troubleshooting) — diagnose engine and integration problems.

## Project

[Roadmap](https://github.com/acidrod/Stockfish.Uci/wiki/Roadmap) · [Platform compatibility](https://github.com/acidrod/Stockfish.Uci/blob/main/docs/compatibility.md) · [Release history](https://github.com/acidrod/Stockfish.Uci/releases) · [Changelog](https://github.com/acidrod/Stockfish.Uci/blob/main/CHANGELOG.md)

[Source code](https://github.com/acidrod/Stockfish.Uci) · [Contributing](https://github.com/acidrod/Stockfish.Uci/blob/main/CONTRIBUTING.md) · [Issues](https://github.com/acidrod/Stockfish.Uci/issues) · [Security policy](https://github.com/acidrod/Stockfish.Uci/blob/main/SECURITY.md)

> This documentation covers v0.1.1. Stockfish.Uci ships managed .NET code only. Your application is responsible for chess rules, board presentation and engine installation. This is an independent project and is not affiliated with or endorsed by the Stockfish project.

## Author and Maintainer

**Rodrigo Alarcón Santini** — Software Engineer | .NET Tech Lead

Stockfish.Uci is an independent open-source project created and maintained by Rodrigo Alarcón Santini.

[![GitHub](https://img.shields.io/badge/GitHub-acidrod-181717?logo=github&logoColor=white)](https://github.com/acidrod) [![LinkedIn](https://img.shields.io/badge/LinkedIn-Rodrigo%20Alarc%C3%B3n%20Santini-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rodrigoalarcon1/)
