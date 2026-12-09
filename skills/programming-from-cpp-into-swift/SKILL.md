---
name: programming-from-cpp-into-swift
description: Use when asked to convert, port, migrate, or rewrite code from C++ into Swift, including mapping types, error handling, memory, concurrency, libraries, and tests, while keeping behavior the same and the result idiomatic. Distinct from [[c-plus-plus-programming]] and [[swift-programming]] (writing the language itself), [[programming-from-swift-into-cpp]] (the reverse direction), [[refactoring]] (restructuring code within one language), and [[test-driven-development]] (writing new code test-first).
---

# Programming from C++ into Swift

Convert C++ code into Swift. The goal is **the same observable behavior in
idiomatic Swift**, not a line-by-line transliteration. A literal translation
usually compiles but keeps C++ habits that Swift developers find hard to
read, maintain, and debug. The facts below summarize each language's usual
behavior; confirm details against the versions and toolchains in use (C++:
https://isocpp.org/, Swift: https://www.swift.org/).

## Input required

- **The source code** and its entry points, with the C++ version and build
  setup.
- **The target**: Swift version, runtime or platform, and style rules.
- **Scope**: a single function, a module, a library, or a whole application;
  one-time rewrite or gradual migration.
- **Behavior to preserve**: tests, specifications, performance targets, file
  and network formats, and public APIs.
- **Dependencies**: third-party libraries the source uses.

If details are missing, state assumptions or ask the questions below once,
then proceed.

## Questions to ask first

Ask in **one batch of at most five questions**, skipping any already answered:

1. What is being converted (size and purpose), and which C++ and Swift
   versions apply?
2. Must the two versions run side by side during the migration, or is it a
   one-time cutover?
3. Which tests, specifications, or sample inputs and outputs define correct
   behavior?
4. Which libraries and platform services does the code depend on?
5. What matters most in the result: performance, readability, matching the old
   API, or minimal change?

## How the two languages differ

| Concept | C++ | Swift |
|---|---|---|
| Paradigm | multi-paradigm: procedural, object-oriented, and generic | multi-paradigm; protocol-oriented, with value types |
| Typing | static, nominal, with `auto` inference | static, nominal, with inference |
| Memory | RAII (constructors, destructors, and smart pointers) | automatic reference counting |
| Abstraction | classes with multiple inheritance, virtual functions, and templates | protocols with extensions, classes, structs, and enums with associated values |
| Generics | templates, resolved at compile time (concepts since C++20) | generics with protocol constraints |
| Absence | `nullptr`; references cannot be null; `std::optional` for optional values | no null; absence is `Optional` (`T?`) |
| Errors | exceptions are the standard mechanism, though many codebases use error codes or `std::expected` (C++23) | `throws` functions with `do`/`try`/`catch`, plus `Result`; `fatalError` for unrecoverable bugs |
| Concurrency | `std::thread`, `std::async`, atomics, mutexes, and coroutines (C++20) | `async`/`await`, structured concurrency, actors, and Grand Central Dispatch |
| Numbers | signed overflow is undefined behavior; unsigned wraps | overflow traps (crashes) unless you use `&+` and related wrapping operators |
| Strings | `std::string` holds bytes; encoding is up to the program | `String` is a collection of `Character` (grapheme clusters); no integer indexing |
| Collections | `std::vector`, `std::unordered_map`, `std::map`, and algorithms over iterators | `Array`, `Dictionary`, and `Set`, all value types |
| Testing | GoogleTest or Catch2 (third party) | Swift Testing or XCTest |
| Build and packages | CMake, with Conan or vcpkg for packages | Swift Package Manager (and Xcode) |
| Naming | varies by project; the standard library uses `snake_case` | `lowerCamelCase` functions, `UpperCamelCase` types |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   system, convert incrementally: keep both running, convert one module at a
   time behind a stable boundary (a library interface, a process boundary, or a
   network API), and retire the C++ code last.
2. **Inventory the source.** List modules, public interfaces, dependencies,
   global state, I/O, configuration, and platform-specific behavior. Mark dead
   code and do not convert it.
3. **Pin behavior with tests first.** Run the existing C++ tests and add
   characterization tests (recorded inputs and outputs) for anything
   untested. These tests are the definition of "done". See [[unit-testing]].
4. **Map dependencies.** For each C++ library, choose a Swift standard
   library feature, a maintained Swift library, or a thin wrapper. Check
   licenses and maintenance status; do not assume an equivalent exists.
5. **Map types and data.** Define the Swift types for the main data
   structures first, including serialization formats, so that stored data and
   network messages stay compatible.
6. **Convert bottom-up.** Start with leaf modules that have few dependencies,
   then work toward the entry points. Convert tests alongside the code, in the
   target's testing style (Swift Testing or XCTest).
7. **Re-express idioms.** Replace C++ patterns with the Swift ones: source
   collections (`std::vector`, `std::unordered_map`, `std::map`, and algorithms over iterators) become target collections (`Array`, `Dictionary`, and `Set`, all value types), and naming
   follows Swift convention (`lowerCamelCase` functions, `UpperCamelCase` types). Do not carry over workarounds for
   C++ limitations that Swift does not have.
8. **Check the difference hazards** (next section) and handle each one
   deliberately.
9. **Verify by comparison.** Run the same inputs through both versions and
   diff the outputs, including error cases, edge cases, and large inputs. Then
   compare performance, memory use, startup time, and resource limits.
10. **Document and clean up.** Record intentional behavior changes, remove
    scaffolding and adapters, and update build, CI, and onboarding notes. See
    [[code-review-checklist]].

## Difference hazards

- **Memory.** C++ uses RAII (constructors, destructors, and smart pointers); Swift uses automatic reference counting. Re-derive ownership and cleanup in the target's terms, and check every place where the source shares or aliases data.
- **Types.** Both are static, but C++ is static, nominal, with `auto` inference and Swift is static, nominal, with inference. Map type by type, and check generics (templates, resolved at compile time (concepts since C++20) versus generics with protocol constraints), subtyping, and implicit conversions.
- **Conditions.** C++: numbers and pointers convert to `bool` implicitly. Swift: conditions must be `Bool`. Rewrite every condition explicitly so that zero, empty, and absent values keep their meaning.
- **Absence.** The source represents absence as `nullptr`; references cannot be null; `std::optional` for optional values. In Swift, absence is part of the type (no null; absence is `Optional` (`T?`)), so audit each null check and make "may be absent" explicit in signatures.
- **Errors.** C++: exceptions are the standard mechanism, though many codebases use error codes or `std::expected` (C++23). Swift: `throws` functions with `do`/`try`/`catch`, plus `Result`; `fatalError` for unrecoverable bugs. Keep the same failure contract: which errors callers can see, and which are bugs.
- **Concurrency.** C++: `std::thread`, `std::async`, atomics, mutexes, and coroutines (C++20). Swift: `async`/`await`, structured concurrency, actors, and Grand Central Dispatch. Do not translate construct by construct; restate what must run in parallel, what must be ordered, and what state is shared, then express it with the target's model.
- **Numbers.** C++: signed overflow is undefined behavior; unsigned wraps. Swift: overflow traps (crashes) unless you use `&+` and related wrapping operators. Check integer widths, overflow, division, rounding, and floating-point formatting, especially in hashing, money, and time code.
- **Strings.** C++: `std::string` holds bytes; encoding is up to the program. Swift: `String` is a collection of `Character` (grapheme clusters); no integer indexing. Length, indexing, slicing, and comparison can give different results for non-ASCII text, so test with accents, emoji, and mixed scripts.
- **Ordering.** C++: `std::unordered_map` order is unspecified; `std::map` is sorted. Swift: `Dictionary` and `Set` order is unspecified and can change between runs. Do not rely on iteration order unless the target guarantees it; sort explicitly where output order matters.

## Output format

Choose the shape that fits the request:

- **Converted code**: the Swift code in fenced blocks, with a short list of
  every place where behavior or structure intentionally differs.
- **Migration plan**: scope, strategy, ordered module list, dependency
  mapping table, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — C++ to Swift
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
  whether a Swift feature or library exists, say so and point to the official
  documentation.
- **Keep data compatible**: file formats, database schemas, and wire
  protocols must not change by accident.
- **Flag what cannot be verified** (platform behavior, performance, undefined
  behavior in the source) instead of guessing.

## Self-check before answering

- Are the versions of C++ and Swift stated or assumed?
- Does every hazard in the list above have a decision?
- Is each dependency mapped to a real, checked Swift equivalent or flagged?
- Do tests exist for the converted behavior, and do they pass in the target?
- Is the output idiomatic Swift, with C++ patterns removed?
- Are intentional behavior differences listed?

## Common pitfalls

- **Transliterating syntax** and keeping C++ structure and naming.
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

> Convert this C++ module into Swift. It parses a CSV file, validates each
> row, and writes the valid rows to a database. Keep the same behavior for
> malformed rows and empty fields, tell me which libraries to use in Swift,
> and list every place where the two languages behave differently.

## Learn more

- C++: [https://isocpp.org/](https://isocpp.org/) for the official documentation.
- Swift: [https://www.swift.org/](https://www.swift.org/) for the official documentation.
- [[c-plus-plus-programming]] for C++.
- [[swift-programming]] for Swift.
- [[programming-from-swift-into-cpp]] for the reverse direction.
- [[refactoring]] for restructuring within one language.
- [[unit-testing]] and [[test-driven-development]] for tests.
- [[code-review-checklist]] for reviewing the result.
