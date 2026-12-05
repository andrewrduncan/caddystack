# 0001: Technology stack

**Status:** Proposed (open). **Date:** 2026-12-05.

Choose the primary language, runtime and core frameworks for the harness.

## Requirements (from the [kickoff](../../raw/2026-12-05-kickoff.md))

1. Runs on Linux, macOS and Windows.
2. Proper object-oriented programming: interfaces, abstract classes, generics, dependency injection. Providers and backings map directly to this.
3. Supports parsed logic: expression evaluation, rules and a workflow DSL.
4. First-class interchange: JSON, XML, YAML, gRPC/JSON-RPC, REST, MCP.

Further criteria to weigh: agent/LLM SDK maturity, durable workflow tooling, the talent pool, packaging and deployment, and performance.

## Candidates

| Option | OOP | Parsed logic | Interchange | Agent ecosystem | Notes |
|---|---|---|---|---|---|
| **C# / .NET** | Strong | Roslyn, expression trees, ANTLR, Sprache/Pidgin | Excellent built-in JSON/XML, gRPC | Good, growing | Single toolchain, cross-platform, single-file deploys |
| **Kotlin or Java / JVM** | Strong | ANTLR, Kotlin DSLs, scripting | Excellent | Good | Mature enterprise integration libraries |
| **TypeScript / Node** | Structural, classes and interfaces | Easy to embed parsers, JS eval sandboxes | Good | Strongest, fastest moving | Weaker runtime type guarantees |
| **Python** | Adequate | Easy (Lark, AST) | Good | Very strong | Dynamic typing; packaging and performance trade-offs |
| **Go** | Weak (no classes or inheritance) | Possible | Good | Moderate | Fails the "proper OOP" requirement |
| **Rust** | Traits, not classical OOP | Strong | Good | Moderate | Steep learning curve, slower to build |

## Initial leaning

C# / .NET or Kotlin best meet "proper OOP plus cross-platform plus interchange". TypeScript has the strongest agent ecosystem. A hybrid (typed core in .NET, with agents reached through MCP and RPC) is also possible. To be decided in the architecture session.

## Decision

Not yet made.
