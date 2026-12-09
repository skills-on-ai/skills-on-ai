---
name: programming-from-swift-into-cpp
description: Use when asked to convert, port, migrate, or rewrite code from Swift into C++, including mapping types, error handling, memory, concurrency, libraries, and tests, while keeping behavior the same and the result idiomatic. Distinct from [[swift-programming]] and [[c-plus-plus-programming]] (writing the language itself), [[programming-from-cpp-into-swift]] (the reverse direction), [[refactoring]] (restructuring code within one language), and [[test-driven-development]] (writing new code test-first).
---

# Programming from Swift into C++

Convert Swift code into C++. The goal is **the same observable behavior in
idiomatic C++**, not a line-by-line transliteration. A literal translation
usually compiles but keeps Swift habits that C++ developers find hard to
read, maintain, and debug. The facts below summarize each language's usual
behavior; confirm details against the versions and toolchains in use (Swift:
https://www.swift.org/, C++: https://isocpp.org/).

## Input required

- **The source code** and its entry points, with the Swift version and build
  setup.
- **The target**: C++ version, runtime or platform, and style rules.
- **Scope**: a single function, a module, a library, or a whole application;
  one-time rewrite or gradual migration.
- **Behavior to preserve**: tests, specifications, performance targets, file
  and network formats, and public APIs.
- **Dependencies**: third-party libraries the source uses.

If details are missing, state assumptions or ask the questions below once,
then proceed.

## Questions to ask first

Ask in **one batch of at most five questions**, skipping any already answered:

1. What is being converted (size and purpose), and which Swift and C++
   versions apply?
2. Must the two versions run side by side during the migration, or is it a
   one-time cutover?
3. Which tests, specifications, or sample inputs and outputs define correct
   behavior?
4. Which libraries and platform services does the code depend on?
5. What matters most in the result: performance, readability, matching the old
   API, or minimal change?

## How the two languages differ

| Concept | Swift | C++ |
|---|---|---|
| Paradigm | multi-paradigm; protocol-oriented, with value types | multi-paradigm: procedural, object-oriented, and generic |
| Typing | static, nominal, with inference | static, nominal, with `auto` inference |
| Memory | automatic reference counting | RAII (constructors, destructors, and smart pointers) |
| Abstraction | protocols with extensions, classes, structs, and enums with associated values | classes with multiple inheritance, virtual functions, and templates |
| Generics | generics with protocol constraints | templates, resolved at compile time (concepts since C++20) |
| Absence | no null; absence is `Optional` (`T?`) | `nullptr`; references cannot be null; `std::optional` for optional values |
| Errors | `throws` functions with `do`/`try`/`catch`, plus `Result`; `fatalError` for unrecoverable bugs | exceptions are the standard mechanism, though many codebases use error codes or `std::expected` (C++23) |
| Concurrency | `async`/`await`, structured concurrency, actors, and Grand Central Dispatch | `std::thread`, `std::async`, atomics, mutexes, and coroutines (C++20) |
| Numbers | overflow traps (crashes) unless you use `&+` and related wrapping operators | signed overflow is undefined behavior; unsigned wraps |
| Strings | `String` is a collection of `Character` (grapheme clusters); no integer indexing | `std::string` holds bytes; encoding is up to the program |
| Collections | `Array`, `Dictionary`, and `Set`, all value types | `std::vector`, `std::unordered_map`, `std::map`, and algorithms over iterators |
| Testing | Swift Testing or XCTest | GoogleTest or Catch2 (third party) |
| Build and packages | Swift Package Manager (and Xcode) | CMake, with Conan or vcpkg for packages |
| Naming | `lowerCamelCase` functions, `UpperCamelCase` types | varies by project; the standard library uses `snake_case` |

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
4. **Map dependencies.** For each Swift library, choose a C++ standard
   library feature, a maintained C++ library, or a thin wrapper. Check
   licenses and maintenance status; do not assume an equivalent exists.
5. **Map types and data.** Define the C++ types for the main data
   structures first, including serialization formats, so that stored data and
   network messages stay compatible.
6. **Convert bottom-up.** Start with leaf modules that have few dependencies,
   then work toward the entry points. Convert tests alongside the code, in the
   target's testing style (GoogleTest or Catch2 (third party)).
7. **Re-express idioms.** Replace Swift patterns with the C++ ones: source
   collections (`Array`, `Dictionary`, and `Set`, all value types) become target collections (`std::vector`, `std::unordered_map`, `std::map`, and algorithms over iterators), and naming
   follows C++ convention (varies by project; the standard library uses `snake_case`). Do not carry over workarounds for
   Swift limitations that C++ does not have.
8. **Check the difference hazards** (next section) and handle each one
   deliberately.
9. **Verify by comparison.** Run the same inputs through both versions and
   diff the outputs, including error cases, edge cases, and large inputs. Then
   compare performance, memory use, startup time, and resource limits.
10. **Document and clean up.** Record intentional behavior changes, remove
    scaffolding and adapters, and update build, CI, and onboarding notes. See
    [[code-review-checklist]].

## Difference hazards

- **Memory.** Swift uses automatic reference counting; C++ uses RAII (constructors, destructors, and smart pointers). Re-derive ownership and cleanup in the target's terms, and check every place where the source shares or aliases data.
- **Types.** Both are static, but Swift is static, nominal, with inference and C++ is static, nominal, with `auto` inference. Map type by type, and check generics (generics with protocol constraints versus templates, resolved at compile time (concepts since C++20)), subtyping, and implicit conversions.
- **Conditions.** Swift: conditions must be `Bool`. C++: numbers and pointers convert to `bool` implicitly. Rewrite every condition explicitly so that zero, empty, and absent values keep their meaning.
- **Absence.** The source encodes absence in types (no null; absence is `Optional` (`T?`)). C++ has `nullptr`; references cannot be null; `std::optional` for optional values, so decide where absent values may occur and document it; the compiler will not catch a missed case.
- **Errors.** Swift: `throws` functions with `do`/`try`/`catch`, plus `Result`; `fatalError` for unrecoverable bugs. C++: exceptions are the standard mechanism, though many codebases use error codes or `std::expected` (C++23). Keep the same failure contract: which errors callers can see, and which are bugs.
- **Concurrency.** Swift: `async`/`await`, structured concurrency, actors, and Grand Central Dispatch. C++: `std::thread`, `std::async`, atomics, mutexes, and coroutines (C++20). Do not translate construct by construct; restate what must run in parallel, what must be ordered, and what state is shared, then express it with the target's model.
- **Numbers.** Swift: overflow traps (crashes) unless you use `&+` and related wrapping operators. C++: signed overflow is undefined behavior; unsigned wraps. Check integer widths, overflow, division, rounding, and floating-point formatting, especially in hashing, money, and time code.
- **Strings.** Swift: `String` is a collection of `Character` (grapheme clusters); no integer indexing. C++: `std::string` holds bytes; encoding is up to the program. Length, indexing, slicing, and comparison can give different results for non-ASCII text, so test with accents, emoji, and mixed scripts.
- **Ordering.** Swift: `Dictionary` and `Set` order is unspecified and can change between runs. C++: `std::unordered_map` order is unspecified; `std::map` is sorted. Do not rely on iteration order unless the target guarantees it; sort explicitly where output order matters.

## Output format

Choose the shape that fits the request:

- **Converted code**: the C++ code in fenced blocks, with a short list of
  every place where behavior or structure intentionally differs.
- **Migration plan**: scope, strategy, ordered module list, dependency
  mapping table, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — Swift to C++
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
  whether a C++ feature or library exists, say so and point to the official
  documentation.
- **Keep data compatible**: file formats, database schemas, and wire
  protocols must not change by accident.
- **Flag what cannot be verified** (platform behavior, performance, undefined
  behavior in the source) instead of guessing.

## Self-check before answering

- Are the versions of Swift and C++ stated or assumed?
- Does every hazard in the list above have a decision?
- Is each dependency mapped to a real, checked C++ equivalent or flagged?
- Do tests exist for the converted behavior, and do they pass in the target?
- Is the output idiomatic C++, with Swift patterns removed?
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

> Convert this Swift module into C++. It parses a CSV file, validates each
> row, and writes the valid rows to a database. Keep the same behavior for
> malformed rows and empty fields, tell me which libraries to use in C++,
> and list every place where the two languages behave differently.

## Learn more

- Swift: [https://www.swift.org/](https://www.swift.org/) for the official documentation.
- C++: [https://isocpp.org/](https://isocpp.org/) for the official documentation.
- [[swift-programming]] for Swift.
- [[c-plus-plus-programming]] for C++.
- [[programming-from-cpp-into-swift]] for the reverse direction.
- [[refactoring]] for restructuring within one language.
- [[unit-testing]] and [[test-driven-development]] for tests.
- [[code-review-checklist]] for reviewing the result.
