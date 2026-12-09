---
name: programming-from-csharp-into-elixir
description: Use when asked to convert, port, migrate, or rewrite code from C# into Elixir, including mapping types, error handling, memory, concurrency, libraries, and tests, while keeping behavior the same and the result idiomatic. Distinct from [[c-sharp-programming]] and [[elixir-programming]] (writing the language itself), [[programming-from-elixir-into-csharp]] (the reverse direction), [[refactoring]] (restructuring code within one language), and [[test-driven-development]] (writing new code test-first).
---

# Programming from C# into Elixir

Convert C# code into Elixir. The goal is **the same observable behavior in
idiomatic Elixir**, not a line-by-line transliteration. A literal translation
usually compiles but keeps C# habits that Elixir developers find hard to
read, maintain, and debug. The facts below summarize each language's usual
behavior; confirm details against the versions and toolchains in use (C#:
https://learn.microsoft.com/dotnet/csharp/, Elixir: https://elixir-lang.org/).

## Input required

- **The source code** and its entry points, with the C# version and build
  setup.
- **The target**: Elixir version, runtime or platform, and style rules.
- **Scope**: a single function, a module, a library, or a whole application;
  one-time rewrite or gradual migration.
- **Behavior to preserve**: tests, specifications, performance targets, file
  and network formats, and public APIs.
- **Dependencies**: third-party libraries the source uses.

If details are missing, state assumptions or ask the questions below once,
then proceed.

## Questions to ask first

Ask in **one batch of at most five questions**, skipping any already answered:

1. What is being converted (size and purpose), and which C# and Elixir
   versions apply?
2. Must the two versions run side by side during the migration, or is it a
   one-time cutover?
3. Which tests, specifications, or sample inputs and outputs define correct
   behavior?
4. Which libraries and platform services does the code depend on?
5. What matters most in the result: performance, readability, matching the old
   API, or minimal change?

## How the two languages differ

| Concept | C# | Elixir |
|---|---|---|
| Paradigm | class-based object-oriented, with LINQ and async/await | functional, with immutable data, running on the Erlang VM (BEAM) |
| Typing | static, nominal | dynamic, strong |
| Memory | a garbage collector | a garbage collector |
| Abstraction | classes, interfaces, structs (value types), records, and single inheritance | modules and functions, pattern matching, protocols, and behaviours; no classes |
| Generics | reified generics, kept at runtime | none (dynamic) |
| Absence | `null` for references; nullable reference types are an opt-in compiler analysis | `nil` |
| Errors | exceptions (unchecked only) | tagged tuples (`{:ok, value}` and `{:error, reason}`) by convention, with exceptions and "let it crash" supervision for unexpected failures |
| Concurrency | `Task` and `async`/`await`, plus threads and the thread pool | lightweight isolated processes that communicate by message passing, organized under supervisors |
| Numbers | fixed-width integers that wrap by default (unchecked context); `checked` blocks throw | arbitrary-precision integers; floats are 64-bit |
| Strings | immutable UTF-16 `string` | UTF-8 binaries |
| Collections | `List<T>`, `Dictionary<K,V>`, `HashSet<T>`, and LINQ | immutable linked lists, tuples, maps, and keyword lists; `Enum` and `Stream` |
| Testing | xUnit, NUnit, or MSTest | ExUnit (built in) |
| Build and packages | the `dotnet` CLI, MSBuild, and NuGet | Mix and Hex |
| Naming | `PascalCase` for methods, types, and properties | `snake_case` functions, `PascalCase` modules |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   system, convert incrementally: keep both running, convert one module at a
   time behind a stable boundary (a library interface, a process boundary, or a
   network API), and retire the C# code last.
2. **Inventory the source.** List modules, public interfaces, dependencies,
   global state, I/O, configuration, and platform-specific behavior. Mark dead
   code and do not convert it.
3. **Pin behavior with tests first.** Run the existing C# tests and add
   characterization tests (recorded inputs and outputs) for anything
   untested. These tests are the definition of "done". See [[unit-testing]].
4. **Map dependencies.** For each C# library, choose a Elixir standard
   library feature, a maintained Elixir library, or a thin wrapper. Check
   licenses and maintenance status; do not assume an equivalent exists.
5. **Map types and data.** Define the Elixir types for the main data
   structures first, including serialization formats, so that stored data and
   network messages stay compatible.
6. **Convert bottom-up.** Start with leaf modules that have few dependencies,
   then work toward the entry points. Convert tests alongside the code, in the
   target's testing style (ExUnit (built in)).
7. **Re-express idioms.** Replace C# patterns with the Elixir ones: source
   collections (`List<T>`, `Dictionary<K,V>`, `HashSet<T>`, and LINQ) become target collections (immutable linked lists, tuples, maps, and keyword lists; `Enum` and `Stream`), and naming
   follows Elixir convention (`snake_case` functions, `PascalCase` modules). Do not carry over workarounds for
   C# limitations that Elixir does not have.
8. **Check the difference hazards** (next section) and handle each one
   deliberately.
9. **Verify by comparison.** Run the same inputs through both versions and
   diff the outputs, including error cases, edge cases, and large inputs. Then
   compare performance, memory use, startup time, and resource limits.
10. **Document and clean up.** Record intentional behavior changes, remove
    scaffolding and adapters, and update build, CI, and onboarding notes. See
    [[code-review-checklist]].

## Difference hazards

- **Memory.** Both languages use a garbage collector, so ownership design often carries over, but check allocator, lifetime, and aliasing rules, which differ in detail.
- **Types.** C# is static and Elixir is dynamic. The compiler no longer enforces the contracts, so keep them as tests, documentation, and runtime checks at module boundaries.
- **Conditions.** C#: conditions must be `bool`. Elixir: only `nil` and `false` are falsy. Rewrite every condition explicitly so that zero, empty, and absent values keep their meaning.
- **Absence.** C#: `null` for references; nullable reference types are an opt-in compiler analysis. Elixir: `nil`. Map each use deliberately, and keep "absent" distinct from "empty" and "zero".
- **Errors.** The source uses exceptions that propagate implicitly; Elixir uses tagged tuples (`{:ok, value}` and `{:error, reason}`) by convention, with exceptions and "let it crash" supervision for unexpected failures. Make every failure path visible in signatures, handle or forward each one, and map exception types to error values.
- **Concurrency.** C#: `Task` and `async`/`await`, plus threads and the thread pool. Elixir: lightweight isolated processes that communicate by message passing, organized under supervisors. Do not translate construct by construct; restate what must run in parallel, what must be ordered, and what state is shared, then express it with the target's model. Shared mutable state usually becomes a process that owns the state.
- **Numbers.** C#: fixed-width integers that wrap by default (unchecked context); `checked` blocks throw. Elixir: arbitrary-precision integers; floats are 64-bit. Check integer widths, overflow, division, rounding, and floating-point formatting, especially in hashing, money, and time code.
- **Strings.** C#: immutable UTF-16 `string`. Elixir: UTF-8 binaries. Length, indexing, slicing, and comparison can give different results for non-ASCII text, so test with accents, emoji, and mixed scripts.
- **Ordering.** C#: `Dictionary` order is not guaranteed. Elixir: map ordering is not a contract, so do not depend on it. Do not rely on iteration order unless the target guarantees it; sort explicitly where output order matters.

## Output format

Choose the shape that fits the request:

- **Converted code**: the Elixir code in fenced blocks, with a short list of
  every place where behavior or structure intentionally differs.
- **Migration plan**: scope, strategy, ordered module list, dependency
  mapping table, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — C# to Elixir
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
  whether a Elixir feature or library exists, say so and point to the official
  documentation.
- **Keep data compatible**: file formats, database schemas, and wire
  protocols must not change by accident.
- **Flag what cannot be verified** (platform behavior, performance, undefined
  behavior in the source) instead of guessing.

## Self-check before answering

- Are the versions of C# and Elixir stated or assumed?
- Does every hazard in the list above have a decision?
- Is each dependency mapped to a real, checked Elixir equivalent or flagged?
- Do tests exist for the converted behavior, and do they pass in the target?
- Is the output idiomatic Elixir, with C# patterns removed?
- Are intentional behavior differences listed?

## Common pitfalls

- **Transliterating syntax** and keeping C# structure and naming.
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

> Convert this C# module into Elixir. It parses a CSV file, validates each
> row, and writes the valid rows to a database. Keep the same behavior for
> malformed rows and empty fields, tell me which libraries to use in Elixir,
> and list every place where the two languages behave differently.

## Learn more

- C#: [https://learn.microsoft.com/dotnet/csharp/](https://learn.microsoft.com/dotnet/csharp/) for the official documentation.
- Elixir: [https://elixir-lang.org/](https://elixir-lang.org/) for the official documentation.
- [[c-sharp-programming]] for C#.
- [[elixir-programming]] for Elixir.
- [[programming-from-elixir-into-csharp]] for the reverse direction.
- [[refactoring]] for restructuring within one language.
- [[unit-testing]] and [[test-driven-development]] for tests.
- [[code-review-checklist]] for reviewing the result.
