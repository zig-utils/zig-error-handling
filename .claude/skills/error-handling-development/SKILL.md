---
name: error-handling-development
description: Develop or integrate zig-error-handling — zero-overhead Result(T, E) type for Zig inspired by Rust Result and neverthrow, with ok/err constructors, map/andThen combinators, fromErrorUnion, and transpose. Use when editing src/result.zig or examples/.
---

# zig-error-handling development

`zig-error-handling` (exported module `result`, minimum Zig `0.15.0` in
`build.zig.zon`) provides a zero-overhead `Result(T, E)` tagged union with
chainable combinators (`map`, `andThen`, `fromErrorUnion`, `transpose`).

## 1. Source map

- Complete implementation & unit tests: [`src/result.zig`](../../../src/result.zig)
- Examples: [`examples/`](../../../examples/)

## 2. Invariants

- **Zero runtime overhead & zero dependencies:** Keep `Result(T, E)` purely
  comptime-generic over `std` with no hidden allocations or dynamic dispatch.
- **Zig error-union interop:** Maintain clean bidirectional conversion with
  native Zig error unions (`fromErrorUnion` / unwrapping helpers) and clear
  comptime type error messages.

## 3. Commands

```bash
zig build test --summary all
zig build example
zig build run-example
```

## 4. Commit conventions

- Push small conventional commits directly to `origin/main` as the human author,
  with no `Co-Authored-By` trailers.
