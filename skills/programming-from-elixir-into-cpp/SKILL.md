---
name: programming-from-elixir-into-cpp
description: Use when asked to convert, port, migrate, or rewrite code from Elixir into C++, including mapping types, error handling, memory, concurrency, libraries, and tests, while keeping behavior the same and the result idiomatic. Distinct from [[elixir-programming]] and [[c-plus-plus-programming]] (writing the language itself), [[programming-from-cpp-into-elixir]] (the reverse direction), [[refactoring]] (restructuring code within one language), and [[test-driven-development]] (writing new code test-first).
---

# Programming from Elixir into C++

Convert Elixir code into C++. The goal is **the same observable behavior in
idiomatic C++**, not a line-by-line transliteration. A literal translation
usually compiles but keeps Elixir habits that C++ developers find hard to
read, maintain, and debug. The facts below summarize each language's usual
behavior; confirm details against the versions and toolchains in use (Elixir:
https://elixir-lang.org/, C++: https://isocpp.org/).

## Input required

- **The source code** and its entry points, with the Elixir version and build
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

1. What is being converted (size and purpose), and which Elixir and C++
   versions apply?
2. Must the two versions run side by side during the migration, or is it a
   one-time cutover?
3. Which tests, specifications, or sample inputs and outputs define correct
   behavior?
4. Which libraries and platform services does the code depend on?
5. What matters most in the result: performance, readability, matching the old
   API, or minimal change?

## How the two languages differ

| Concept | Elixir | C++ |
|---|---|---|
| Paradigm | functional, with immutable data, running on the Erlang VM (BEAM) | multi-paradigm: procedural, object-oriented, and generic |
| Typing | dynamic, strong | static, nominal, with `auto` inference |
| Memory | a garbage collector | RAII (constructors, destructors, and smart pointers) |
| Abstraction | modules and functions, pattern matching, protocols, and behaviours; no classes | classes with multiple inheritance, virtual functions, and templates |
| Generics | none (dynamic) | templates, resolved at compile time (concepts since C++20) |
| Absence | `nil` | `nullptr`; references cannot be null; `std::optional` for optional values |
| Errors | tagged tuples (`{:ok, value}` and `{:error, reason}`) by convention, with exceptions and "let it crash" supervision for unexpected failures | exceptions are the standard mechanism, though many codebases use error codes or `std::expected` (C++23) |
| Concurrency | lightweight isolated processes that communicate by message passing, organized under supervisors | `std::thread`, `std::async`, atomics, mutexes, and coroutines (C++20) |
| Numbers | arbitrary-precision integers; floats are 64-bit | signed overflow is undefined behavior; unsigned wraps |
| Strings | UTF-8 binaries | `std::string` holds bytes; encoding is up to the program |
| Collections | immutable linked lists, tuples, maps, and keyword lists; `Enum` and `Stream` | `std::vector`, `std::unordered_map`, `std::map`, and algorithms over iterators |
| Testing | ExUnit (built in) | GoogleTest or Catch2 (third party) |
| Build and packages | Mix and Hex | CMake, with Conan or vcpkg for packages |
| Naming | `snake_case` functions, `PascalCase` modules | varies by project; the standard library uses `snake_case` |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   system, convert incrementally: keep both running, convert one module at a
   time behind a stable boundary (a library interface, a process boundary, or a
   network API), and retire the Elixir code last.
2. **Inventory the source.** List modules, public interfaces, dependencies,
   global state, I/O, configuration, and platform-specific behavior. Mark dead
   code and do not convert it.
3. **Pin behavior with tests first.** Run the existing Elixir tests and add
   characterization tests (recorded inputs and outputs) for anything
   untested. These tests are the definition of "done". See [[unit-testing]].
4. **Map dependencies.** For each Elixir library, choose a C++ standard
   library feature, a maintained C++ library, or a thin wrapper. Check
   licenses and maintenance status; do not assume an equivalent exists.
5. **Map types and data.** Define the C++ types for the main data
   structures first, including serialization formats, so that stored data and
   network messages stay compatible.
6. **Convert bottom-up.** Start with leaf modules that have few dependencies,
   then work toward the entry points. Convert tests alongside the code, in the
   target's testing style (GoogleTest or Catch2 (third party)).
7. **Re-express idioms.** Replace Elixir patterns with the C++ ones: source
   collections (immutable linked lists, tuples, maps, and keyword lists; `Enum` and `Stream`) become target collections (`std::vector`, `std::unordered_map`, `std::map`, and algorithms over iterators), and naming
   follows C++ convention (varies by project; the standard library uses `snake_case`). Do not carry over workarounds for
   Elixir limitations that C++ does not have.
8. **Check the difference hazards** (next section) and handle each one
   deliberately.
9. **Verify by comparison.** Run the same inputs through both versions and
   diff the outputs, including error cases, edge cases, and large inputs. Then
   compare performance, memory use, startup time, and resource limits.
10. **Document and clean up.** Record intentional behavior changes, remove
    scaffolding and adapters, and update build, CI, and onboarding notes. See
    [[code-review-checklist]].

## Difference hazards

- **Memory.** The source relies on a garbage collector, so object lifetimes are implicit. Decide who owns each value, when it is released, and how reference cycles are avoided before writing C++ code (C++ uses RAII (constructors, destructors, and smart pointers)).
- **Types.** Elixir is dynamic and C++ is static. Infer concrete types from usage and tests, not from the widest possible type; turn ad hoc dictionaries, hashes, and tuples into named types; and decide how to model values that can have several shapes (C++ offers classes with multiple inheritance, virtual functions, and templates).
- **Conditions.** Elixir: only `nil` and `false` are falsy. C++: numbers and pointers convert to `bool` implicitly. Rewrite every condition explicitly so that zero, empty, and absent values keep their meaning.
- **Absence.** Elixir: `nil`. C++: `nullptr`; references cannot be null; `std::optional` for optional values. Map each use deliberately, and keep "absent" distinct from "empty" and "zero".
- **Errors.** The source returns errors as values (tagged tuples (`{:ok, value}` and `{:error, reason}`) by convention, with exceptions and "let it crash" supervision for unexpected failures); C++ uses exceptions are the standard mechanism, though many codebases use error codes or `std::expected` (C++23). Convert to exceptions only at points where the caller can recover, and make sure no error value is silently ignored in the process.
- **Concurrency.** Elixir: lightweight isolated processes that communicate by message passing, organized under supervisors. C++: `std::thread`, `std::async`, atomics, mutexes, and coroutines (C++20). Do not translate construct by construct; restate what must run in parallel, what must be ordered, and what state is shared, then express it with the target's model. Process isolation and supervision have no direct equivalent, so design restart and failure handling explicitly.
- **Numbers.** Elixir: arbitrary-precision integers; floats are 64-bit. C++: signed overflow is undefined behavior; unsigned wraps. Check integer widths, overflow, division, rounding, and floating-point formatting, especially in hashing, money, and time code.
- **Strings.** Elixir: UTF-8 binaries. C++: `std::string` holds bytes; encoding is up to the program. Length, indexing, slicing, and comparison can give different results for non-ASCII text, so test with accents, emoji, and mixed scripts.
- **Ordering.** Elixir: map ordering is not a contract, so do not depend on it. C++: `std::unordered_map` order is unspecified; `std::map` is sorted. Do not rely on iteration order unless the target guarantees it; sort explicitly where output order matters.

## Output format

Choose the shape that fits the request:

- **Converted code**: the C++ code in fenced blocks, with a short list of
  every place where behavior or structure intentionally differs.
- **Migration plan**: scope, strategy, ordered module list, dependency
  mapping table, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — Elixir to C++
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

- Are the versions of Elixir and C++ stated or assumed?
- Does every hazard in the list above have a decision?
- Is each dependency mapped to a real, checked C++ equivalent or flagged?
- Do tests exist for the converted behavior, and do they pass in the target?
- Is the output idiomatic C++, with Elixir patterns removed?
- Are intentional behavior differences listed?

## Common pitfalls

- **Transliterating syntax** and keeping Elixir structure and naming.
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

> Convert this Elixir module into C++. It parses a CSV file, validates each
> row, and writes the valid rows to a database. Keep the same behavior for
> malformed rows and empty fields, tell me which libraries to use in C++,
> and list every place where the two languages behave differently.

## Learn more

- Elixir: [https://elixir-lang.org/](https://elixir-lang.org/) for the official documentation.
- C++: [https://isocpp.org/](https://isocpp.org/) for the official documentation.
- [[elixir-programming]] for Elixir.
- [[c-plus-plus-programming]] for C++.
- [[programming-from-cpp-into-elixir]] for the reverse direction.
- [[refactoring]] for restructuring within one language.
- [[unit-testing]] and [[test-driven-development]] for tests.
- [[code-review-checklist]] for reviewing the result.
