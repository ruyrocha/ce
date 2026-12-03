# cê

A C compiler that compiles real software, including itself :)

## What?

`cê` is an optimizing C11 compiler written in Rust, with no LLVM and no
Cranelift. It has its own preprocessor, parser and type checker, an SSA
intermediate representation, and backends for x86-64 and AArch64. It writes ELF
object files directly and uses the system linker only for the final link.

## Why?

Most hobby compilers stop at "hello world". `cê` aims at the line where a
compiler becomes a real tool: it builds large, real programs and makes them
fast.

## Hardcore feature

The optimizer and code generator:

- SSA construction and graph-coloring register allocation with coalescing
- Inlining, sparse conditional constant propagation, global value numbering,
  loop-invariant code motion and dead-code elimination
- Correct System V and AAPCS64 ABI handling, including structs passed by value
  and variadic functions

## Verifiable

- `cê` builds SQLite, Lua and itself. SQLite passes the sqllogictest suite, Lua
  passes its official test suite, and the compiler reaches a fixed point when it
  rebuilds itself.
- 100,000 random programs generated with Csmith produce the same checksums when
  compiled by `cê` and by `gcc`, with zero miscompilations.
- On Lua's benchmarks and SQLite's `speedtest1`, `cê -O` runs within 1.5x of
  `gcc -O1`.

## Scope

About 6 weeks: preprocessor and parser; type checker and IR; x86-64 backend;
optimizer and register allocator; AArch64 backend; real-world builds and Csmith.
