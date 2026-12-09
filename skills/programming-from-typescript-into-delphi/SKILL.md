---
name: programming-from-typescript-into-delphi
description: Use when asked to convert, port, migrate, or rewrite code from TypeScript into Delphi, including mapping types, error handling, memory, concurrency, libraries, and tests, while keeping behavior the same and the result idiomatic. Distinct from [[typescript-programming]] and [[delphi-programming]] (writing the language itself), [[programming-from-delphi-into-typescript]] (the reverse direction), [[refactoring]] (restructuring code within one language), and [[test-driven-development]] (writing new code test-first).
---

# Programming from TypeScript into Delphi

Convert TypeScript code into Delphi. The goal is **the same observable behavior in
idiomatic Delphi**, not a line-by-line transliteration. A literal translation
usually compiles but keeps TypeScript habits that Delphi developers find hard to
read, maintain, and debug. The facts below summarize each language's usual
behavior; confirm details against the versions and toolchains in use (TypeScript:
https://www.typescriptlang.org/, Delphi: https://docwiki.embarcadero.com/).

## Input required

- **The source code** and its entry points, with the TypeScript version and build
  setup.
- **The target**: Delphi version, runtime or platform, and style rules.
- **Scope**: a single function, a module, a library, or a whole application;
  one-time rewrite or gradual migration.
- **Behavior to preserve**: tests, specifications, performance targets, file
  and network formats, and public APIs.
- **Dependencies**: third-party libraries the source uses.

If details are missing, state assumptions or ask the questions below once,
then proceed.

## Questions to ask first

Ask in **one batch of at most five questions**, skipping any already answered:

1. What is being converted (size and purpose), and which TypeScript and Delphi
   versions apply?
2. Must the two versions run side by side during the migration, or is it a
   one-time cutover?
3. Which tests, specifications, or sample inputs and outputs define correct
   behavior?
4. Which libraries and platform services does the code depend on?
5. What matters most in the result: performance, readability, matching the old
   API, or minimal change?

## How the two languages differ

| Concept | TypeScript | Delphi |
|---|---|---|
| Paradigm | JavaScript with a static type system | Object Pascal: object-oriented and component-based, with a visual form designer |
| Typing | static, structural, erased at compile time | static, nominal |
| Memory | a garbage collector | manual allocation and freeing |
| Abstraction | structural interfaces and types, classes, unions | classes with single inheritance, interfaces, and records |
| Generics | generics, erased at compile time | generics (since Delphi 2009) |
| Absence | `null` and `undefined`; `strictNullChecks` makes them explicit in types | `nil` for object and pointer references |
| Errors | exceptions with `throw` (thrown values are untyped), plus rejected promises | exceptions with `try`/`except`/`finally` |
| Concurrency | a single-threaded event loop with promises and `async`/`await`; workers for parallelism | `TThread`, the Parallel Programming Library (`TTask`), and the UI main thread |
| Numbers | numbers are 64-bit floating point; `bigint` is a separate type | fixed-width integers; overflow checking is a compiler option, off by default |
| Strings | UTF-16 strings; indexing and length count code units | UTF-16 `string`, indexed from 1 in classic code |
| Collections | `Array`, `Map`, `Set`, and object types | `TList<T>`, `TDictionary<K,V>`, and arrays |
| Testing | Jest, Vitest, or the built-in `node:test` | DUnitX |
| Build and packages | npm (or pnpm or yarn), package.json, and `tsc` or a bundler | RAD Studio, MSBuild, and the GetIt package manager |
| Naming | `camelCase` functions, `PascalCase` types and classes | `PascalCase`, with a `T` prefix on types and `F` on fields |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   system, convert incrementally: keep both running, convert one module at a
   time behind a stable boundary (a library interface, a process boundary, or a
   network API), and retire the TypeScript code last.
2. **Inventory the source.** List modules, public interfaces, dependencies,
   global state, I/O, configuration, and platform-specific behavior. Mark dead
   code and do not convert it.
3. **Pin behavior with tests first.** Run the existing TypeScript tests and add
   characterization tests (recorded inputs and outputs) for anything
   untested. These tests are the definition of "done". See [[unit-testing]].
4. **Map dependencies.** For each TypeScript library, choose a Delphi standard
   library feature, a maintained Delphi library, or a thin wrapper. Check
   licenses and maintenance status; do not assume an equivalent exists.
5. **Map types and data.** Define the Delphi types for the main data
   structures first, including serialization formats, so that stored data and
   network messages stay compatible.
6. **Convert bottom-up.** Start with leaf modules that have few dependencies,
   then work toward the entry points. Convert tests alongside the code, in the
   target's testing style (DUnitX).
7. **Re-express idioms.** Replace TypeScript patterns with the Delphi ones: source
   collections (`Array`, `Map`, `Set`, and object types) become target collections (`TList<T>`, `TDictionary<K,V>`, and arrays), and naming
   follows Delphi convention (`PascalCase`, with a `T` prefix on types and `F` on fields). Do not carry over workarounds for
   TypeScript limitations that Delphi does not have.
8. **Check the difference hazards** (next section) and handle each one
   deliberately.
9. **Verify by comparison.** Run the same inputs through both versions and
   diff the outputs, including error cases, edge cases, and large inputs. Then
   compare performance, memory use, startup time, and resource limits.
10. **Document and clean up.** Record intentional behavior changes, remove
    scaffolding and adapters, and update build, CI, and onboarding notes. See
    [[code-review-checklist]].

## Difference hazards

- **Memory.** The source relies on a garbage collector, so object lifetimes are implicit. Decide who owns each value, when it is released, and how reference cycles are avoided before writing Delphi code (Delphi uses manual allocation and freeing).
- **Types.** Both are static, but TypeScript is static, structural, erased at compile time and Delphi is static, nominal. Map type by type, and check generics (generics, erased at compile time versus generics (since Delphi 2009)), subtyping, and implicit conversions.
- **Conditions.** TypeScript: JavaScript truthiness applies. Delphi: conditions must be `Boolean`. Rewrite every condition explicitly so that zero, empty, and absent values keep their meaning.
- **Absence.** The source encodes absence in types (`null` and `undefined`; `strictNullChecks` makes them explicit in types). Delphi has `nil` for object and pointer references, so decide where absent values may occur and document it; the compiler will not catch a missed case.
- **Errors.** TypeScript: exceptions with `throw` (thrown values are untyped), plus rejected promises. Delphi: exceptions with `try`/`except`/`finally`. Keep the same failure contract: which errors callers can see, and which are bugs.
- **Concurrency.** TypeScript: a single-threaded event loop with promises and `async`/`await`; workers for parallelism. Delphi: `TThread`, the Parallel Programming Library (`TTask`), and the UI main thread. Do not translate construct by construct; restate what must run in parallel, what must be ordered, and what state is shared, then express it with the target's model.
- **Numbers.** TypeScript: numbers are 64-bit floating point; `bigint` is a separate type. Delphi: fixed-width integers; overflow checking is a compiler option, off by default. Check integer widths, overflow, division, rounding, and floating-point formatting, especially in hashing, money, and time code.
- **Strings.** TypeScript: UTF-16 strings; indexing and length count code units. Delphi: UTF-16 `string`, indexed from 1 in classic code. Length, indexing, slicing, and comparison can give different results for non-ASCII text, so test with accents, emoji, and mixed scripts.
- **Ordering.** TypeScript: objects and `Map` keep insertion order. Delphi: `TDictionary` order is not guaranteed. Do not rely on iteration order unless the target guarantees it; sort explicitly where output order matters.
- **Indexing.** TypeScript string indexing is 0-based in typical code and Delphi is 1-based. Adjust every index, slice bound, and loop limit.

## Output format

Choose the shape that fits the request:

- **Converted code**: the Delphi code in fenced blocks, with a short list of
  every place where behavior or structure intentionally differs.
- **Migration plan**: scope, strategy, ordered module list, dependency
  mapping table, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — TypeScript to Delphi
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
  whether a Delphi feature or library exists, say so and point to the official
  documentation.
- **Keep data compatible**: file formats, database schemas, and wire
  protocols must not change by accident.
- **Flag what cannot be verified** (platform behavior, performance, undefined
  behavior in the source) instead of guessing.

## Self-check before answering

- Are the versions of TypeScript and Delphi stated or assumed?
- Does every hazard in the list above have a decision?
- Is each dependency mapped to a real, checked Delphi equivalent or flagged?
- Do tests exist for the converted behavior, and do they pass in the target?
- Is the output idiomatic Delphi, with TypeScript patterns removed?
- Are intentional behavior differences listed?

## Common pitfalls

- **Transliterating syntax** and keeping TypeScript structure and naming.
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

> Convert this TypeScript module into Delphi. It parses a CSV file, validates each
> row, and writes the valid rows to a database. Keep the same behavior for
> malformed rows and empty fields, tell me which libraries to use in Delphi,
> and list every place where the two languages behave differently.

## Learn more

- TypeScript: [https://www.typescriptlang.org/](https://www.typescriptlang.org/) for the official documentation.
- Delphi: [https://docwiki.embarcadero.com/](https://docwiki.embarcadero.com/) for the official documentation.
- [[typescript-programming]] for TypeScript.
- [[delphi-programming]] for Delphi.
- [[programming-from-delphi-into-typescript]] for the reverse direction.
- [[refactoring]] for restructuring within one language.
- [[unit-testing]] and [[test-driven-development]] for tests.
- [[code-review-checklist]] for reviewing the result.
