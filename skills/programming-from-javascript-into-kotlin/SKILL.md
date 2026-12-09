---
name: programming-from-javascript-into-kotlin
description: Use when asked to convert, port, migrate, or rewrite code from JavaScript into Kotlin, including mapping types, error handling, memory, concurrency, libraries, and tests, while keeping behavior the same and the result idiomatic. Distinct from [[javascript-programming]] and [[kotlin-programming]] (writing the language itself), [[programming-from-kotlin-into-javascript]] (the reverse direction), [[refactoring]] (restructuring code within one language), and [[test-driven-development]] (writing new code test-first).
---

# Programming from JavaScript into Kotlin

Convert JavaScript code into Kotlin. The goal is **the same observable behavior in
idiomatic Kotlin**, not a line-by-line transliteration. A literal translation
usually compiles but keeps JavaScript habits that Kotlin developers find hard to
read, maintain, and debug. The facts below summarize each language's usual
behavior; confirm details against the versions and toolchains in use (JavaScript:
https://developer.mozilla.org/docs/Web/JavaScript, Kotlin: https://kotlinlang.org/).

## Input required

- **The source code** and its entry points, with the JavaScript version and build
  setup.
- **The target**: Kotlin version, runtime or platform, and style rules.
- **Scope**: a single function, a module, a library, or a whole application;
  one-time rewrite or gradual migration.
- **Behavior to preserve**: tests, specifications, performance targets, file
  and network formats, and public APIs.
- **Dependencies**: third-party libraries the source uses.

If details are missing, state assumptions or ask the questions below once,
then proceed.

## Questions to ask first

Ask in **one batch of at most five questions**, skipping any already answered:

1. What is being converted (size and purpose), and which JavaScript and Kotlin
   versions apply?
2. Must the two versions run side by side during the migration, or is it a
   one-time cutover?
3. Which tests, specifications, or sample inputs and outputs define correct
   behavior?
4. Which libraries and platform services does the code depend on?
5. What matters most in the result: performance, readability, matching the old
   API, or minimal change?

## How the two languages differ

| Concept | JavaScript | Kotlin |
|---|---|---|
| Paradigm | multi-paradigm; first-class functions and prototype-based objects with class syntax | object-oriented and functional; concise, interoperable with Java |
| Typing | dynamic, weak (implicit coercion) | static, nominal, with inference |
| Memory | a garbage collector | a garbage collector |
| Abstraction | prototypes and `class` syntax; duck typing | classes, interfaces, data classes, sealed classes, and extension functions |
| Generics | none (dynamic) | generics (erased on the JVM, with `reified` for inline functions) |
| Absence | both `null` and `undefined` | nullable types (`T?`) checked by the compiler |
| Errors | exceptions with `throw`, plus rejected promises | unchecked exceptions, plus `Result` |
| Concurrency | a single-threaded event loop with promises and `async`/`await`; workers for parallelism | coroutines with structured concurrency, plus JVM threads |
| Numbers | numbers are 64-bit floating point (exact integers only up to 2^53 - 1); `BigInt` is a separate type | fixed-width integers that wrap on overflow on the JVM |
| Strings | UTF-16 strings; indexing and length count code units | immutable `String` (UTF-16 on the JVM) |
| Collections | `Array`, `Map`, `Set`, and plain objects | read-only and mutable `List`, `Map`, and `Set` interfaces, with functional operators |
| Testing | Jest, Vitest, or the built-in `node:test` | `kotlin.test` or JUnit |
| Build and packages | npm (or pnpm or yarn) and package.json | Gradle (or Maven) |
| Naming | `camelCase` functions, `PascalCase` classes | `camelCase` functions, `PascalCase` classes |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   system, convert incrementally: keep both running, convert one module at a
   time behind a stable boundary (a library interface, a process boundary, or a
   network API), and retire the JavaScript code last.
2. **Inventory the source.** List modules, public interfaces, dependencies,
   global state, I/O, configuration, and platform-specific behavior. Mark dead
   code and do not convert it.
3. **Pin behavior with tests first.** Run the existing JavaScript tests and add
   characterization tests (recorded inputs and outputs) for anything
   untested. These tests are the definition of "done". See [[unit-testing]].
4. **Map dependencies.** For each JavaScript library, choose a Kotlin standard
   library feature, a maintained Kotlin library, or a thin wrapper. Check
   licenses and maintenance status; do not assume an equivalent exists.
5. **Map types and data.** Define the Kotlin types for the main data
   structures first, including serialization formats, so that stored data and
   network messages stay compatible.
6. **Convert bottom-up.** Start with leaf modules that have few dependencies,
   then work toward the entry points. Convert tests alongside the code, in the
   target's testing style (`kotlin.test` or JUnit).
7. **Re-express idioms.** Replace JavaScript patterns with the Kotlin ones: source
   collections (`Array`, `Map`, `Set`, and plain objects) become target collections (read-only and mutable `List`, `Map`, and `Set` interfaces, with functional operators), and naming
   follows Kotlin convention (`camelCase` functions, `PascalCase` classes). Do not carry over workarounds for
   JavaScript limitations that Kotlin does not have.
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
- **Types.** JavaScript is dynamic and Kotlin is static. Infer concrete types from usage and tests, not from the widest possible type; turn ad hoc dictionaries, hashes, and tuples into named types; and decide how to model values that can have several shapes (Kotlin offers classes, interfaces, data classes, sealed classes, and extension functions).
- **Conditions.** JavaScript: truthiness: `0`, empty string, `NaN`, `null`, and `undefined` are falsy; empty arrays and objects are truthy. Kotlin: conditions must be `Boolean`. Rewrite every condition explicitly so that zero, empty, and absent values keep their meaning.
- **Absence.** The source represents absence as both `null` and `undefined`. In Kotlin, absence is part of the type (nullable types (`T?`) checked by the compiler), so audit each null check and make "may be absent" explicit in signatures.
- **Errors.** JavaScript: exceptions with `throw`, plus rejected promises. Kotlin: unchecked exceptions, plus `Result`. Keep the same failure contract: which errors callers can see, and which are bugs.
- **Concurrency.** JavaScript: a single-threaded event loop with promises and `async`/`await`; workers for parallelism. Kotlin: coroutines with structured concurrency, plus JVM threads. Do not translate construct by construct; restate what must run in parallel, what must be ordered, and what state is shared, then express it with the target's model.
- **Numbers.** JavaScript: numbers are 64-bit floating point (exact integers only up to 2^53 - 1); `BigInt` is a separate type. Kotlin: fixed-width integers that wrap on overflow on the JVM. Check integer widths, overflow, division, rounding, and floating-point formatting, especially in hashing, money, and time code.
- **Strings.** JavaScript: UTF-16 strings; indexing and length count code units. Kotlin: immutable `String` (UTF-16 on the JVM). Length, indexing, slicing, and comparison can give different results for non-ASCII text, so test with accents, emoji, and mixed scripts.
- **Ordering.** JavaScript: objects and `Map` keep insertion order (integer-like object keys sort first). Kotlin: `mutableMapOf` returns a `LinkedHashMap`, so insertion order is kept. Do not rely on iteration order unless the target guarantees it; sort explicitly where output order matters.

## Output format

Choose the shape that fits the request:

- **Converted code**: the Kotlin code in fenced blocks, with a short list of
  every place where behavior or structure intentionally differs.
- **Migration plan**: scope, strategy, ordered module list, dependency
  mapping table, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — JavaScript to Kotlin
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
  whether a Kotlin feature or library exists, say so and point to the official
  documentation.
- **Keep data compatible**: file formats, database schemas, and wire
  protocols must not change by accident.
- **Flag what cannot be verified** (platform behavior, performance, undefined
  behavior in the source) instead of guessing.

## Self-check before answering

- Are the versions of JavaScript and Kotlin stated or assumed?
- Does every hazard in the list above have a decision?
- Is each dependency mapped to a real, checked Kotlin equivalent or flagged?
- Do tests exist for the converted behavior, and do they pass in the target?
- Is the output idiomatic Kotlin, with JavaScript patterns removed?
- Are intentional behavior differences listed?

## Common pitfalls

- **Transliterating syntax** and keeping JavaScript structure and naming.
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

> Convert this JavaScript module into Kotlin. It parses a CSV file, validates each
> row, and writes the valid rows to a database. Keep the same behavior for
> malformed rows and empty fields, tell me which libraries to use in Kotlin,
> and list every place where the two languages behave differently.

## Learn more

- JavaScript: [https://developer.mozilla.org/docs/Web/JavaScript](https://developer.mozilla.org/docs/Web/JavaScript) for the official documentation.
- Kotlin: [https://kotlinlang.org/](https://kotlinlang.org/) for the official documentation.
- [[javascript-programming]] for JavaScript.
- [[kotlin-programming]] for Kotlin.
- [[programming-from-kotlin-into-javascript]] for the reverse direction.
- [[refactoring]] for restructuring within one language.
- [[unit-testing]] and [[test-driven-development]] for tests.
- [[code-review-checklist]] for reviewing the result.
