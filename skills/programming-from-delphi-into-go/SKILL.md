---
name: programming-from-delphi-into-go
description: Use when asked to convert, port, migrate, or rewrite code from Delphi into Go, including mapping types, error handling, memory, concurrency, libraries, and tests, while keeping behavior the same and the result idiomatic. Distinct from [[delphi-programming]] and [[go-programming]] (writing the language itself), [[programming-from-go-into-delphi]] (the reverse direction), [[refactoring]] (restructuring code within one language), and [[test-driven-development]] (writing new code test-first).
---

# Programming from Delphi into Go

Convert Delphi code into Go. The goal is **the same observable behavior in
idiomatic Go**, not a line-by-line transliteration. A literal translation
usually compiles but keeps Delphi habits that Go developers find hard to
read, maintain, and debug. The facts below summarize each language's usual
behavior; confirm details against the versions and toolchains in use (Delphi:
https://docwiki.embarcadero.com/, Go: https://go.dev/).

## Input required

- **The source code** and its entry points, with the Delphi version and build
  setup.
- **The target**: Go version, runtime or platform, and style rules.
- **Scope**: a single function, a module, a library, or a whole application;
  one-time rewrite or gradual migration.
- **Behavior to preserve**: tests, specifications, performance targets, file
  and network formats, and public APIs.
- **Dependencies**: third-party libraries the source uses.

If details are missing, state assumptions or ask the questions below once,
then proceed.

## Questions to ask first

Ask in **one batch of at most five questions**, skipping any already answered:

1. What is being converted (size and purpose), and which Delphi and Go
   versions apply?
2. Must the two versions run side by side during the migration, or is it a
   one-time cutover?
3. Which tests, specifications, or sample inputs and outputs define correct
   behavior?
4. Which libraries and platform services does the code depend on?
5. What matters most in the result: performance, readability, matching the old
   API, or minimal change?

## How the two languages differ

| Concept | Delphi | Go |
|---|---|---|
| Paradigm | Object Pascal: object-oriented and component-based, with a visual form designer | procedural and concurrent; small language with structs and interfaces |
| Typing | static, nominal | static, with structural interfaces |
| Memory | manual allocation and freeing | a garbage collector |
| Abstraction | classes with single inheritance, interfaces, and records | implicitly satisfied interfaces and struct embedding (no inheritance) |
| Generics | generics (since Delphi 2009) | type parameters (since Go 1.18) |
| Absence | `nil` for object and pointer references | `nil` for pointers, slices, maps, channels, functions, and interfaces; every type has a usable zero value |
| Errors | exceptions with `try`/`except`/`finally` | values: functions return an `error` as the last result; `panic` for unrecoverable bugs |
| Concurrency | `TThread`, the Parallel Programming Library (`TTask`), and the UI main thread | goroutines and channels, with `sync` primitives and `context` for cancellation |
| Numbers | fixed-width integers; overflow checking is a compiler option, off by default | fixed-width integers that wrap on overflow |
| Strings | UTF-16 `string`, indexed from 1 in classic code | immutable UTF-8 byte strings; `range` yields runes (code points) |
| Collections | `TList<T>`, `TDictionary<K,V>`, and arrays | slices and maps; arrays are fixed-size values |
| Testing | DUnitX | `testing` package run by `go test` |
| Build and packages | RAD Studio, MSBuild, and the GetIt package manager | Go modules |
| Naming | `PascalCase`, with a `T` prefix on types and `F` on fields | `MixedCaps`; a capital first letter exports the name |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   system, convert incrementally: keep both running, convert one module at a
   time behind a stable boundary (a library interface, a process boundary, or a
   network API), and retire the Delphi code last.
2. **Inventory the source.** List modules, public interfaces, dependencies,
   global state, I/O, configuration, and platform-specific behavior. Mark dead
   code and do not convert it.
3. **Pin behavior with tests first.** Run the existing Delphi tests and add
   characterization tests (recorded inputs and outputs) for anything
   untested. These tests are the definition of "done". See [[unit-testing]].
4. **Map dependencies.** For each Delphi library, choose a Go standard
   library feature, a maintained Go library, or a thin wrapper. Check
   licenses and maintenance status; do not assume an equivalent exists.
5. **Map types and data.** Define the Go types for the main data
   structures first, including serialization formats, so that stored data and
   network messages stay compatible.
6. **Convert bottom-up.** Start with leaf modules that have few dependencies,
   then work toward the entry points. Convert tests alongside the code, in the
   target's testing style (`testing` package run by `go test`).
7. **Re-express idioms.** Replace Delphi patterns with the Go ones: source
   collections (`TList<T>`, `TDictionary<K,V>`, and arrays) become target collections (slices and maps; arrays are fixed-size values), and naming
   follows Go convention (`MixedCaps`; a capital first letter exports the name). Do not carry over workarounds for
   Delphi limitations that Go does not have.
8. **Check the difference hazards** (next section) and handle each one
   deliberately.
9. **Verify by comparison.** Run the same inputs through both versions and
   diff the outputs, including error cases, edge cases, and large inputs. Then
   compare performance, memory use, startup time, and resource limits.
10. **Document and clean up.** Record intentional behavior changes, remove
    scaffolding and adapters, and update build, CI, and onboarding notes. See
    [[code-review-checklist]].

## Difference hazards

- **Memory.** The source uses manual allocation and freeing. Remove explicit frees and destructors, but keep timely cleanup of files, sockets, locks, and handles: a garbage collector runs finalizers at unpredictable times, so use Go's resource-closing construct instead.
- **Types.** Both are static, but Delphi is static, nominal and Go is static, with structural interfaces. Map type by type, and check generics (generics (since Delphi 2009) versus type parameters (since Go 1.18)), subtyping, and implicit conversions.
- **Conditions.** Delphi: conditions must be `Boolean`. Go: conditions must be `bool`. Rewrite every condition explicitly so that zero, empty, and absent values keep their meaning.
- **Absence.** Delphi: `nil` for object and pointer references. Go: `nil` for pointers, slices, maps, channels, functions, and interfaces; every type has a usable zero value. Map each use deliberately, and keep "absent" distinct from "empty" and "zero".
- **Errors.** The source uses exceptions that propagate implicitly; Go uses values: functions return an `error` as the last result; `panic` for unrecoverable bugs. Make every failure path visible in signatures, handle or forward each one, and map exception types to error values.
- **Concurrency.** Delphi: `TThread`, the Parallel Programming Library (`TTask`), and the UI main thread. Go: goroutines and channels, with `sync` primitives and `context` for cancellation. Do not translate construct by construct; restate what must run in parallel, what must be ordered, and what state is shared, then express it with the target's model.
- **Numbers.** Delphi: fixed-width integers; overflow checking is a compiler option, off by default. Go: fixed-width integers that wrap on overflow. Check integer widths, overflow, division, rounding, and floating-point formatting, especially in hashing, money, and time code.
- **Strings.** Delphi: UTF-16 `string`, indexed from 1 in classic code. Go: immutable UTF-8 byte strings; `range` yields runes (code points). Length, indexing, slicing, and comparison can give different results for non-ASCII text, so test with accents, emoji, and mixed scripts.
- **Ordering.** Delphi: `TDictionary` order is not guaranteed. Go: map iteration order is deliberately randomized. Do not rely on iteration order unless the target guarantees it; sort explicitly where output order matters.
- **Indexing.** Delphi string indexing is 1-based in typical code and Go is 0-based. Adjust every index, slice bound, and loop limit.
- **UI.** If the Delphi code includes VCL or FireMonkey forms, the UI framework is a separate decision. Separate business logic from form code first, and convert the logic before the screens.

## Output format

Choose the shape that fits the request:

- **Converted code**: the Go code in fenced blocks, with a short list of
  every place where behavior or structure intentionally differs.
- **Migration plan**: scope, strategy, ordered module list, dependency
  mapping table, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — Delphi to Go
Scope: [files or modules]
Behavior preserved by: [tests, sample data]
Dependency mapping: [source library -> target choice]
Intentional differences: [list]
Open questions and risks: [list]
```

## Ground rules

- **Behavior first, style second.** Match the observable behavior, then make
  the code idiomatic.
- **Test before and after.** Never convert code that has no tests without
  first adding characterization tests.
- **Convert in small steps** that build and pass tests at each step.
- **Do not invent** library names, APIs, or language features; if unsure
  whether a Go feature or library exists, say so and point to the official
  documentation.
- **Keep data compatible**: file formats, database schemas, and wire
  protocols must not change by accident.
- **Flag what cannot be verified** (platform behavior, performance, undefined
  behavior in the source) instead of guessing.

## Self-check before answering

- Are the versions of Delphi and Go stated or assumed?
- Does every hazard in the list above have a decision?
- Is each dependency mapped to a real, checked Go equivalent or flagged?
- Do tests exist for the converted behavior, and do they pass in the target?
- Is the output idiomatic Go, with Delphi patterns removed?
- Are intentional behavior differences listed?

## Common pitfalls

- **Transliterating syntax** and keeping Delphi structure and naming.
- **Converting without tests**, so regressions are invisible.
- **Big-bang rewrites** of large systems with no side-by-side period.
- **Ignoring numeric semantics**: overflow, division, and floating-point
  differences change results silently.
- **Ignoring string encoding** and indexing differences.
- **Relying on iteration order** that the target does not guarantee.
- **Dropping error paths** because the target handles errors differently.
- **Assuming a library has an equivalent** with the same behavior.
- **Changing data formats** while converting the code.
- **Forgetting the build, CI, deployment, and tooling** around the code.

## Example prompt

> Convert this Delphi module into Go. It parses a CSV file, validates each
> row, and writes the valid rows to a database. Keep the same behavior for
> malformed rows and empty fields, tell me which libraries to use in Go,
> and list every place where the two languages behave differently.

## Learn more

- Delphi: [https://docwiki.embarcadero.com/](https://docwiki.embarcadero.com/) for the official documentation.
- Go: [https://go.dev/](https://go.dev/) for the official documentation.
- [[delphi-programming]] for Delphi.
- [[go-programming]] for Go.
- [[programming-from-go-into-delphi]] for the reverse direction.
- [[refactoring]] for restructuring within one language.
- [[unit-testing]] and [[test-driven-development]] for tests.
- [[code-review-checklist]] for reviewing the result.
