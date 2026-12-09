---
name: programming-from-go-into-zig
description: Use when asked to convert, port, migrate, or rewrite code from Go into Zig, including mapping types, error handling, memory, concurrency, libraries, and tests, while keeping behavior the same and the result idiomatic. Distinct from [[go-programming]] and [[zig-programming]] (writing the language itself), [[programming-from-zig-into-go]] (the reverse direction), [[refactoring]] (restructuring code within one language), and [[test-driven-development]] (writing new code test-first).
---

# Programming from Go into Zig

Convert Go code into Zig. The goal is **the same observable behavior in
idiomatic Zig**, not a line-by-line transliteration. A literal translation
usually compiles but keeps Go habits that Zig developers find hard to
read, maintain, and debug. The facts below summarize each language's usual
behavior; confirm details against the versions and toolchains in use (Go:
https://go.dev/, Zig: https://ziglang.org/).

## Input required

- **The source code** and its entry points, with the Go version and build
  setup.
- **The target**: Zig version, runtime or platform, and style rules.
- **Scope**: a single function, a module, a library, or a whole application;
  one-time rewrite or gradual migration.
- **Behavior to preserve**: tests, specifications, performance targets, file
  and network formats, and public APIs.
- **Dependencies**: third-party libraries the source uses.

If details are missing, state assumptions or ask the questions below once,
then proceed.

## Questions to ask first

Ask in **one batch of at most five questions**, skipping any already answered:

1. What is being converted (size and purpose), and which Go and Zig
   versions apply?
2. Must the two versions run side by side during the migration, or is it a
   one-time cutover?
3. Which tests, specifications, or sample inputs and outputs define correct
   behavior?
4. Which libraries and platform services does the code depend on?
5. What matters most in the result: performance, readability, matching the old
   API, or minimal change?

## How the two languages differ

| Concept | Go | Zig |
|---|---|---|
| Paradigm | procedural and concurrent; small language with structs and interfaces | procedural, close to the machine, with compile-time execution |
| Typing | static, with structural interfaces | static, nominal |
| Memory | a garbage collector | manual allocation and freeing |
| Abstraction | implicitly satisfied interfaces and struct embedding (no inheritance) | structs, tagged unions, and compile-time duck typing; no inheritance |
| Generics | type parameters (since Go 1.18) | `comptime` parameters and types |
| Absence | `nil` for pointers, slices, maps, channels, functions, and interfaces; every type has a usable zero value | no null pointers by default; absence is an optional (`?T`) |
| Errors | values: functions return an `error` as the last result; `panic` for unrecoverable bugs | values: error unions (`!T`) with `try`, `catch`, and `errdefer` |
| Concurrency | goroutines and channels, with `sync` primitives and `context` for cancellation | threads in the standard library; check the current release for async support |
| Numbers | fixed-width integers that wrap on overflow | overflow is detected illegal behavior in safe build modes; wrapping operators (`+%`) are explicit |
| Strings | immutable UTF-8 byte strings; `range` yields runes (code points) | byte slices (`[]const u8`); UTF-8 by convention |
| Collections | slices and maps; arrays are fixed-size values | standard-library containers such as `ArrayList` and `HashMap`, with the allocator passed explicitly |
| Testing | `testing` package run by `go test` | built-in `test` blocks run by `zig test` |
| Build and packages | Go modules | `build.zig` and `build.zig.zon` |
| Naming | `MixedCaps`; a capital first letter exports the name | `camelCase` functions, `snake_case` variables, `TitleCase` types |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   system, convert incrementally: keep both running, convert one module at a
   time behind a stable boundary (a library interface, a process boundary, or a
   network API), and retire the Go code last.
2. **Inventory the source.** List modules, public interfaces, dependencies,
   global state, I/O, configuration, and platform-specific behavior. Mark dead
   code and do not convert it.
3. **Pin behavior with tests first.** Run the existing Go tests and add
   characterization tests (recorded inputs and outputs) for anything
   untested. These tests are the definition of "done". See [[unit-testing]].
4. **Map dependencies.** For each Go library, choose a Zig standard
   library feature, a maintained Zig library, or a thin wrapper. Check
   licenses and maintenance status; do not assume an equivalent exists.
5. **Map types and data.** Define the Zig types for the main data
   structures first, including serialization formats, so that stored data and
   network messages stay compatible.
6. **Convert bottom-up.** Start with leaf modules that have few dependencies,
   then work toward the entry points. Convert tests alongside the code, in the
   target's testing style (built-in `test` blocks run by `zig test`).
7. **Re-express idioms.** Replace Go patterns with the Zig ones: source
   collections (slices and maps; arrays are fixed-size values) become target collections (standard-library containers such as `ArrayList` and `HashMap`, with the allocator passed explicitly), and naming
   follows Zig convention (`camelCase` functions, `snake_case` variables, `TitleCase` types). Do not carry over workarounds for
   Go limitations that Zig does not have.
8. **Check the difference hazards** (next section) and handle each one
   deliberately.
9. **Verify by comparison.** Run the same inputs through both versions and
   diff the outputs, including error cases, edge cases, and large inputs. Then
   compare performance, memory use, startup time, and resource limits.
10. **Document and clean up.** Record intentional behavior changes, remove
    scaffolding and adapters, and update build, CI, and onboarding notes. See
    [[code-review-checklist]].

## Difference hazards

- **Memory.** The source relies on a garbage collector, so object lifetimes are implicit. Decide who owns each value, when it is released, and how reference cycles are avoided before writing Zig code (Zig uses manual allocation and freeing).
- **Types.** Both are static, but Go is static, with structural interfaces and Zig is static, nominal. Map type by type, and check generics (type parameters (since Go 1.18) versus `comptime` parameters and types), subtyping, and implicit conversions.
- **Absence.** The source represents absence as `nil` for pointers, slices, maps, channels, functions, and interfaces; every type has a usable zero value. In Zig, absence is part of the type (no null pointers by default; absence is an optional (`?T`)), so audit each null check and make "may be absent" explicit in signatures.
- **Errors.** Go: values: functions return an `error` as the last result; `panic` for unrecoverable bugs. Zig: values: error unions (`!T`) with `try`, `catch`, and `errdefer`. Keep the same failure contract: which errors callers can see, and which are bugs.
- **Concurrency.** Go: goroutines and channels, with `sync` primitives and `context` for cancellation. Zig: threads in the standard library; check the current release for async support. Do not translate construct by construct; restate what must run in parallel, what must be ordered, and what state is shared, then express it with the target's model.
- **Numbers.** Go: fixed-width integers that wrap on overflow. Zig: overflow is detected illegal behavior in safe build modes; wrapping operators (`+%`) are explicit. Check integer widths, overflow, division, rounding, and floating-point formatting, especially in hashing, money, and time code.
- **Strings.** Go: immutable UTF-8 byte strings; `range` yields runes (code points). Zig: byte slices (`[]const u8`); UTF-8 by convention. Length, indexing, slicing, and comparison can give different results for non-ASCII text, so test with accents, emoji, and mixed scripts.
- **Ordering.** Go: map iteration order is deliberately randomized. Zig: `HashMap` order is unspecified. Do not rely on iteration order unless the target guarantees it; sort explicitly where output order matters.

## Output format

Choose the shape that fits the request:

- **Converted code**: the Zig code in fenced blocks, with a short list of
  every place where behavior or structure intentionally differs.
- **Migration plan**: scope, strategy, ordered module list, dependency
  mapping table, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — Go to Zig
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
  whether a Zig feature or library exists, say so and point to the official
  documentation.
- **Keep data compatible**: file formats, database schemas, and wire
  protocols must not change by accident.
- **Flag what cannot be verified** (platform behavior, performance, undefined
  behavior in the source) instead of guessing.

## Self-check before answering

- Are the versions of Go and Zig stated or assumed?
- Does every hazard in the list above have a decision?
- Is each dependency mapped to a real, checked Zig equivalent or flagged?
- Do tests exist for the converted behavior, and do they pass in the target?
- Is the output idiomatic Zig, with Go patterns removed?
- Are intentional behavior differences listed?

## Common pitfalls

- **Transliterating syntax** and keeping Go structure and naming.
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

> Convert this Go module into Zig. It parses a CSV file, validates each
> row, and writes the valid rows to a database. Keep the same behavior for
> malformed rows and empty fields, tell me which libraries to use in Zig,
> and list every place where the two languages behave differently.

## Learn more

- Go: [https://go.dev/](https://go.dev/) for the official documentation.
- Zig: [https://ziglang.org/](https://ziglang.org/) for the official documentation.
- [[go-programming]] for Go.
- [[zig-programming]] for Zig.
- [[programming-from-zig-into-go]] for the reverse direction.
- [[refactoring]] for restructuring within one language.
- [[unit-testing]] and [[test-driven-development]] for tests.
- [[code-review-checklist]] for reviewing the result.
