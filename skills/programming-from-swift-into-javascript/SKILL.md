---
name: programming-from-swift-into-javascript
description: Use when asked to convert, port, migrate, or rewrite code from Swift into JavaScript, including mapping types, error handling, memory, concurrency, libraries, and tests, while keeping behavior the same and the result idiomatic. Distinct from [[swift-programming]] and [[javascript-programming]] (writing the language itself), [[programming-from-javascript-into-swift]] (the reverse direction), [[refactoring]] (restructuring code within one language), and [[test-driven-development]] (writing new code test-first).
---

# Programming from Swift into JavaScript

Convert Swift code into JavaScript. The goal is **the same observable behavior in
idiomatic JavaScript**, not a line-by-line transliteration. A literal translation
usually compiles but keeps Swift habits that JavaScript developers find hard to
read, maintain, and debug. The facts below summarize each language's usual
behavior; confirm details against the versions and toolchains in use (Swift:
https://www.swift.org/, JavaScript: https://developer.mozilla.org/docs/Web/JavaScript).

## Input required

- **The source code** and its entry points, with the Swift version and build
  setup.
- **The target**: JavaScript version, runtime or platform, and style rules.
- **Scope**: a single function, a module, a library, or a whole application;
  one-time rewrite or gradual migration.
- **Behavior to preserve**: tests, specifications, performance targets, file
  and network formats, and public APIs.
- **Dependencies**: third-party libraries the source uses.

If details are missing, state assumptions or ask the questions below once,
then proceed.

## Questions to ask first

Ask in **one batch of at most five questions**, skipping any already answered:

1. What is being converted (size and purpose), and which Swift and JavaScript
   versions apply?
2. Must the two versions run side by side during the migration, or is it a
   one-time cutover?
3. Which tests, specifications, or sample inputs and outputs define correct
   behavior?
4. Which libraries and platform services does the code depend on?
5. What matters most in the result: performance, readability, matching the old
   API, or minimal change?

## How the two languages differ

| Concept | Swift | JavaScript |
|---|---|---|
| Paradigm | multi-paradigm; protocol-oriented, with value types | multi-paradigm; first-class functions and prototype-based objects with class syntax |
| Typing | static, nominal, with inference | dynamic, weak (implicit coercion) |
| Memory | automatic reference counting | a garbage collector |
| Abstraction | protocols with extensions, classes, structs, and enums with associated values | prototypes and `class` syntax; duck typing |
| Generics | generics with protocol constraints | none (dynamic) |
| Absence | no null; absence is `Optional` (`T?`) | both `null` and `undefined` |
| Errors | `throws` functions with `do`/`try`/`catch`, plus `Result`; `fatalError` for unrecoverable bugs | exceptions with `throw`, plus rejected promises |
| Concurrency | `async`/`await`, structured concurrency, actors, and Grand Central Dispatch | a single-threaded event loop with promises and `async`/`await`; workers for parallelism |
| Numbers | overflow traps (crashes) unless you use `&+` and related wrapping operators | numbers are 64-bit floating point (exact integers only up to 2^53 - 1); `BigInt` is a separate type |
| Strings | `String` is a collection of `Character` (grapheme clusters); no integer indexing | UTF-16 strings; indexing and length count code units |
| Collections | `Array`, `Dictionary`, and `Set`, all value types | `Array`, `Map`, `Set`, and plain objects |
| Testing | Swift Testing or XCTest | Jest, Vitest, or the built-in `node:test` |
| Build and packages | Swift Package Manager (and Xcode) | npm (or pnpm or yarn) and package.json |
| Naming | `lowerCamelCase` functions, `UpperCamelCase` types | `camelCase` functions, `PascalCase` classes |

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
4. **Map dependencies.** For each Swift library, choose a JavaScript standard
   library feature, a maintained JavaScript library, or a thin wrapper. Check
   licenses and maintenance status; do not assume an equivalent exists.
5. **Map types and data.** Define the JavaScript types for the main data
   structures first, including serialization formats, so that stored data and
   network messages stay compatible.
6. **Convert bottom-up.** Start with leaf modules that have few dependencies,
   then work toward the entry points. Convert tests alongside the code, in the
   target's testing style (Jest, Vitest, or the built-in `node:test`).
7. **Re-express idioms.** Replace Swift patterns with the JavaScript ones: source
   collections (`Array`, `Dictionary`, and `Set`, all value types) become target collections (`Array`, `Map`, `Set`, and plain objects), and naming
   follows JavaScript convention (`camelCase` functions, `PascalCase` classes). Do not carry over workarounds for
   Swift limitations that JavaScript does not have.
8. **Check the difference hazards** (next section) and handle each one
   deliberately.
9. **Verify by comparison.** Run the same inputs through both versions and
   diff the outputs, including error cases, edge cases, and large inputs. Then
   compare performance, memory use, startup time, and resource limits.
10. **Document and clean up.** Record intentional behavior changes, remove
    scaffolding and adapters, and update build, CI, and onboarding notes. See
    [[code-review-checklist]].

## Difference hazards

- **Memory.** The source uses automatic reference counting. Remove explicit frees and destructors, but keep timely cleanup of files, sockets, locks, and handles: a garbage collector runs finalizers at unpredictable times, so use JavaScript's resource-closing construct instead.
- **Types.** Swift is static and JavaScript is dynamic. The compiler no longer enforces the contracts, so keep them as tests, documentation, and runtime checks at module boundaries.
- **Conditions.** Swift: conditions must be `Bool`. JavaScript: truthiness: `0`, empty string, `NaN`, `null`, and `undefined` are falsy; empty arrays and objects are truthy. Rewrite every condition explicitly so that zero, empty, and absent values keep their meaning.
- **Absence.** The source encodes absence in types (no null; absence is `Optional` (`T?`)). JavaScript has both `null` and `undefined`, so decide where absent values may occur and document it; the compiler will not catch a missed case.
- **Errors.** Swift: `throws` functions with `do`/`try`/`catch`, plus `Result`; `fatalError` for unrecoverable bugs. JavaScript: exceptions with `throw`, plus rejected promises. Keep the same failure contract: which errors callers can see, and which are bugs.
- **Concurrency.** Swift: `async`/`await`, structured concurrency, actors, and Grand Central Dispatch. JavaScript: a single-threaded event loop with promises and `async`/`await`; workers for parallelism. Do not translate construct by construct; restate what must run in parallel, what must be ordered, and what state is shared, then express it with the target's model. Blocking calls must become asynchronous because there is one thread.
- **Numbers.** Swift: overflow traps (crashes) unless you use `&+` and related wrapping operators. JavaScript: numbers are 64-bit floating point (exact integers only up to 2^53 - 1); `BigInt` is a separate type. Check integer widths, overflow, division, rounding, and floating-point formatting, especially in hashing, money, and time code.
- **Strings.** Swift: `String` is a collection of `Character` (grapheme clusters); no integer indexing. JavaScript: UTF-16 strings; indexing and length count code units. Length, indexing, slicing, and comparison can give different results for non-ASCII text, so test with accents, emoji, and mixed scripts.
- **Ordering.** Swift: `Dictionary` and `Set` order is unspecified and can change between runs. JavaScript: objects and `Map` keep insertion order (integer-like object keys sort first). Do not rely on iteration order unless the target guarantees it; sort explicitly where output order matters.

## Output format

Choose the shape that fits the request:

- **Converted code**: the JavaScript code in fenced blocks, with a short list of
  every place where behavior or structure intentionally differs.
- **Migration plan**: scope, strategy, ordered module list, dependency
  mapping table, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — Swift to JavaScript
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
  whether a JavaScript feature or library exists, say so and point to the official
  documentation.
- **Keep data compatible**: file formats, database schemas, and wire
  protocols must not change by accident.
- **Flag what cannot be verified** (platform behavior, performance, undefined
  behavior in the source) instead of guessing.

## Self-check before answering

- Are the versions of Swift and JavaScript stated or assumed?
- Does every hazard in the list above have a decision?
- Is each dependency mapped to a real, checked JavaScript equivalent or flagged?
- Do tests exist for the converted behavior, and do they pass in the target?
- Is the output idiomatic JavaScript, with Swift patterns removed?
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

> Convert this Swift module into JavaScript. It parses a CSV file, validates each
> row, and writes the valid rows to a database. Keep the same behavior for
> malformed rows and empty fields, tell me which libraries to use in JavaScript,
> and list every place where the two languages behave differently.

## Learn more

- Swift: [https://www.swift.org/](https://www.swift.org/) for the official documentation.
- JavaScript: [https://developer.mozilla.org/docs/Web/JavaScript](https://developer.mozilla.org/docs/Web/JavaScript) for the official documentation.
- [[swift-programming]] for Swift.
- [[javascript-programming]] for JavaScript.
- [[programming-from-javascript-into-swift]] for the reverse direction.
- [[refactoring]] for restructuring within one language.
- [[unit-testing]] and [[test-driven-development]] for tests.
- [[code-review-checklist]] for reviewing the result.
