---
name: programming-from-swift-into-zig
description: Use when asked to convert, port, migrate, or rewrite code from Swift into Zig, including mapping types, error handling, memory, concurrency, libraries, and tests, while keeping behavior the same and the result idiomatic. Distinct from [[swift-programming]] and [[zig-programming]] (writing the language itself), [[programming-from-zig-into-swift]] (the reverse direction), [[refactoring]] (restructuring code within one language), and [[test-driven-development]] (writing new code test-first).
---

# Programming from Swift into Zig

Convert Swift code into Zig. The goal is **the same observable behavior in
idiomatic Zig**, not a line-by-line transliteration. A literal translation
usually compiles but keeps Swift habits that Zig developers find hard to
read, maintain, and debug. The facts below summarize each language's usual
behavior; confirm details against the versions and toolchains in use (Swift:
https://www.swift.org/, Zig: https://ziglang.org/).

## Input required

- **The source code** and its entry points, with the Swift version and build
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

1. What is being converted (size and purpose), and which Swift and Zig
   versions apply?
2. Must the two versions run side by side during the migration, or is it a
   one-time cutover?
3. Which tests, specifications, or sample inputs and outputs define correct
   behavior?
4. Which libraries and platform services does the code depend on?
5. What matters most in the result: performance, readability, matching the old
   API, or minimal change?

## How the two languages differ

| Concept | Swift | Zig |
|---|---|---|
| Paradigm | multi-paradigm; protocol-oriented, with value types | procedural, close to the machine, with compile-time execution |
| Typing | static, nominal, with inference | static, nominal |
| Memory | automatic reference counting | manual allocation and freeing |
| Abstraction | protocols with extensions, classes, structs, and enums with associated values | structs, tagged unions, and compile-time duck typing; no inheritance |
| Generics | generics with protocol constraints | `comptime` parameters and types |
| Absence | no null; absence is `Optional` (`T?`) | no null pointers by default; absence is an optional (`?T`) |
| Errors | `throws` functions with `do`/`try`/`catch`, plus `Result`; `fatalError` for unrecoverable bugs | values: error unions (`!T`) with `try`, `catch`, and `errdefer` |
| Concurrency | `async`/`await`, structured concurrency, actors, and Grand Central Dispatch | threads in the standard library; check the current release for async support |
| Numbers | overflow traps (crashes) unless you use `&+` and related wrapping operators | overflow is detected illegal behavior in safe build modes; wrapping operators (`+%`) are explicit |
| Strings | `String` is a collection of `Character` (grapheme clusters); no integer indexing | byte slices (`[]const u8`); UTF-8 by convention |
| Collections | `Array`, `Dictionary`, and `Set`, all value types | standard-library containers such as `ArrayList` and `HashMap`, with the allocator passed explicitly |
| Testing | Swift Testing or XCTest | built-in `test` blocks run by `zig test` |
| Build and packages | Swift Package Manager (and Xcode) | `build.zig` and `build.zig.zon` |
| Naming | `lowerCamelCase` functions, `UpperCamelCase` types | `camelCase` functions, `snake_case` variables, `TitleCase` types |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   system, convert incrementally: keep both running, convert one module at a
   time behind a stable boundary (a library interface, a process boundary, or a
   network API), and retire the Swift code last.
2. **Inventory the source.** List modules, public interfaces, dependencies,
   global state, I/O, configuration, and platform-specific behavior. Mark dead
   code and do not convert it.
3. **Pin behavior with tests first.** Run the existing Swift tests and add
   characterization tests (recorded inputs and outputs) for anything
   untested. These tests are the definition of "done". See [[unit-testing]].
4. **Map dependencies.** For each Swift library, choose a Zig standard
   library feature, a maintained Zig library, or a thin wrapper. Check
   licenses and maintenance status; do not assume an equivalent exists.
5. **Map types and data.** Define the Zig types for the main data
   structures first, including serialization formats, so that stored data and
   network messages stay compatible.
6. **Convert bottom-up.** Start with leaf modules that have few dependencies,
   then work toward the entry points. Convert tests alongside the code, in the
   target's testing style (built-in `test` blocks run by `zig test`).
7. **Re-express idioms.** Replace Swift patterns with the Zig ones: source
   collections (`Array`, `Dictionary`, and `Set`, all value types) become target collections (standard-library containers such as `ArrayList` and `HashMap`, with the allocator passed explicitly), and naming
   follows Zig convention (`camelCase` functions, `snake_case` variables, `TitleCase` types). Do not carry over workarounds for
   Swift limitations that Zig does not have.
8. **Check the difference hazards** (next section) and handle each one
   deliberately.
9. **Verify by comparison.** Run the same inputs through both versions and
   diff the outputs, including error cases, edge cases, and large inputs. Then
   compare performance, memory use, startup time, and resource limits.
10. **Document and clean up.** Record intentional behavior changes, remove
    scaffolding and adapters, and update build, CI, and onboarding notes. See
    [[code-review-checklist]].

## Difference hazards

- **Memory.** Swift uses automatic reference counting; Zig uses manual allocation and freeing. Re-derive ownership and cleanup in the target's terms, and check every place where the source shares or aliases data.
- **Types.** Both are static, but Swift is static, nominal, with inference and Zig is static, nominal. Map type by type, and check generics (generics with protocol constraints versus `comptime` parameters and types), subtyping, and implicit conversions.
- **Conditions.** Swift: conditions must be `Bool`. Zig: conditions must be `bool`. Rewrite every condition explicitly so that zero, empty, and absent values keep their meaning.
- **Absence.** Swift: no null; absence is `Optional` (`T?`). Zig: no null pointers by default; absence is an optional (`?T`). Map each use deliberately, and keep "absent" distinct from "empty" and "zero".
- **Errors.** The source uses exceptions that propagate implicitly; Zig uses values: error unions (`!T`) with `try`, `catch`, and `errdefer`. Make every failure path visible in signatures, handle or forward each one, and map exception types to error values.
- **Concurrency.** Swift: `async`/`await`, structured concurrency, actors, and Grand Central Dispatch. Zig: threads in the standard library; check the current release for async support. Do not translate construct by construct; restate what must run in parallel, what must be ordered, and what state is shared, then express it with the target's model.
- **Numbers.** Swift: overflow traps (crashes) unless you use `&+` and related wrapping operators. Zig: overflow is detected illegal behavior in safe build modes; wrapping operators (`+%`) are explicit. Check integer widths, overflow, division, rounding, and floating-point formatting, especially in hashing, money, and time code.
- **Strings.** Swift: `String` is a collection of `Character` (grapheme clusters); no integer indexing. Zig: byte slices (`[]const u8`); UTF-8 by convention. Length, indexing, slicing, and comparison can give different results for non-ASCII text, so test with accents, emoji, and mixed scripts.
- **Ordering.** Swift: `Dictionary` and `Set` order is unspecified and can change between runs. Zig: `HashMap` order is unspecified. Do not rely on iteration order unless the target guarantees it; sort explicitly where output order matters.

## Output format

Choose the shape that fits the request:

- **Converted code**: the Zig code in fenced blocks, with a short list of
  every place where behavior or structure intentionally differs.
- **Migration plan**: scope, strategy, ordered module list, dependency
  mapping table, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — Swift to Zig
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

- Are the versions of Swift and Zig stated or assumed?
- Does every hazard in the list above have a decision?
- Is each dependency mapped to a real, checked Zig equivalent or flagged?
- Do tests exist for the converted behavior, and do they pass in the target?
- Is the output idiomatic Zig, with Swift patterns removed?
- Are intentional behavior differences listed?

## Common pitfalls

- **Transliterating syntax** and keeping Swift structure and naming.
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

> Convert this Swift module into Zig. It parses a CSV file, validates each
> row, and writes the valid rows to a database. Keep the same behavior for
> malformed rows and empty fields, tell me which libraries to use in Zig,
> and list every place where the two languages behave differently.

## Learn more

- Swift: [https://www.swift.org/](https://www.swift.org/) for the official documentation.
- Zig: [https://ziglang.org/](https://ziglang.org/) for the official documentation.
- [[swift-programming]] for Swift.
- [[zig-programming]] for Zig.
- [[programming-from-zig-into-swift]] for the reverse direction.
- [[refactoring]] for restructuring within one language.
- [[unit-testing]] and [[test-driven-development]] for tests.
- [[code-review-checklist]] for reviewing the result.
