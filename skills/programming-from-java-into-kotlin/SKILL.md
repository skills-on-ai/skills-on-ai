---
name: programming-from-java-into-kotlin
description: Use when asked to convert, port, migrate, or rewrite code from Java into Kotlin, including mapping types, error handling, memory, concurrency, libraries, and tests, while keeping behavior the same and the result idiomatic. Distinct from [[java-programming]] and [[kotlin-programming]] (writing the language itself), [[programming-from-kotlin-into-java]] (the reverse direction), [[refactoring]] (restructuring code within one language), and [[test-driven-development]] (writing new code test-first).
---

# Programming from Java into Kotlin

Convert Java code into Kotlin. The goal is **the same observable behavior in
idiomatic Kotlin**, not a line-by-line transliteration. A literal translation
usually compiles but keeps Java habits that Kotlin developers find hard to
read, maintain, and debug. The facts below summarize each language's usual
behavior; confirm details against the versions and toolchains in use (Java:
https://dev.java/, Kotlin: https://kotlinlang.org/).

## Pair-specific notes

Both run on the JVM and Kotlin calls Java directly, so convert one file at a time inside a single project. IntelliJ IDEA includes a Java-to-Kotlin converter; treat its output as a first draft and review nullability (types from Java are "platform types" with unknown nullness), properties instead of getters and setters, and default or named arguments instead of overloads and builders.

## Input required

- **The source code** and its entry points, with the Java version and build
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

1. What is being converted (size and purpose), and which Java and Kotlin
   versions apply?
2. Must the two versions run side by side during the migration, or is it a
   one-time cutover?
3. Which tests, specifications, or sample inputs and outputs define correct
   behavior?
4. Which libraries and platform services does the code depend on?
5. What matters most in the result: performance, readability, matching the old
   API, or minimal change?

## How the two languages differ

| Concept | Java | Kotlin |
|---|---|---|
| Paradigm | class-based object-oriented, with lambdas and streams | object-oriented and functional; concise, interoperable with Java |
| Typing | static, nominal | static, nominal, with inference |
| Memory | a garbage collector | a garbage collector |
| Abstraction | classes, interfaces, abstract classes, and single inheritance; records and sealed types in recent versions | classes, interfaces, data classes, sealed classes, and extension functions |
| Generics | generics with type erasure at runtime | generics (erased on the JVM, with `reified` for inline functions) |
| Absence | `null` for any reference; `Optional` is a library convention | nullable types (`T?`) checked by the compiler |
| Errors | exceptions, both checked and unchecked | unchecked exceptions, plus `Result` |
| Concurrency | threads, executors, `CompletableFuture`, and virtual threads in recent versions | coroutines with structured concurrency, plus JVM threads |
| Numbers | fixed-width integers that wrap on overflow; `BigInteger` for arbitrary size | fixed-width integers that wrap on overflow on the JVM |
| Strings | immutable UTF-16 `String` | immutable `String` (UTF-16 on the JVM) |
| Collections | `ArrayList`, `HashMap`, `HashSet`, and the streams API | read-only and mutable `List`, `Map`, and `Set` interfaces, with functional operators |
| Testing | JUnit | `kotlin.test` or JUnit |
| Build and packages | Maven or Gradle, with Maven Central | Gradle (or Maven) |
| Naming | `camelCase` methods, `PascalCase` classes | `camelCase` functions, `PascalCase` classes |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   system, convert incrementally: keep both running, convert one module at a
   time behind a stable boundary (a library interface, a process boundary, or a
   network API), and retire the Java code last.
2. **Inventory the source.** List modules, public interfaces, dependencies,
   global state, I/O, configuration, and platform-specific behavior. Mark dead
   code and do not convert it.
3. **Pin behavior with tests first.** Run the existing Java tests and add
   characterization tests (recorded inputs and outputs) for anything
   untested. These tests are the definition of "done". See [[unit-testing]].
4. **Map dependencies.** For each Java library, choose a Kotlin standard
   library feature, a maintained Kotlin library, or a thin wrapper. Check
   licenses and maintenance status; do not assume an equivalent exists.
5. **Map types and data.** Define the Kotlin types for the main data
   structures first, including serialization formats, so that stored data and
   network messages stay compatible.
6. **Convert bottom-up.** Start with leaf modules that have few dependencies,
   then work toward the entry points. Convert tests alongside the code, in the
   target's testing style (`kotlin.test` or JUnit).
7. **Re-express idioms.** Replace Java patterns with the Kotlin ones: source
   collections (`ArrayList`, `HashMap`, `HashSet`, and the streams API) become target collections (read-only and mutable `List`, `Map`, and `Set` interfaces, with functional operators), and naming
   follows Kotlin convention (`camelCase` functions, `PascalCase` classes). Do not carry over workarounds for
   Java limitations that Kotlin does not have.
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
- **Types.** Both are static, but Java is static, nominal and Kotlin is static, nominal, with inference. Map type by type, and check generics (generics with type erasure at runtime versus generics (erased on the JVM, with `reified` for inline functions)), subtyping, and implicit conversions.
- **Conditions.** Java: conditions must be `boolean`. Kotlin: conditions must be `Boolean`. Rewrite every condition explicitly so that zero, empty, and absent values keep their meaning.
- **Absence.** The source represents absence as `null` for any reference; `Optional` is a library convention. In Kotlin, absence is part of the type (nullable types (`T?`) checked by the compiler), so audit each null check and make "may be absent" explicit in signatures.
- **Errors.** Java: exceptions, both checked and unchecked. Kotlin: unchecked exceptions, plus `Result`. Keep the same failure contract: which errors callers can see, and which are bugs.
- **Concurrency.** Java: threads, executors, `CompletableFuture`, and virtual threads in recent versions. Kotlin: coroutines with structured concurrency, plus JVM threads. Do not translate construct by construct; restate what must run in parallel, what must be ordered, and what state is shared, then express it with the target's model.
- **Numbers.** Java: fixed-width integers that wrap on overflow; `BigInteger` for arbitrary size. Kotlin: fixed-width integers that wrap on overflow on the JVM. Check integer widths, overflow, division, rounding, and floating-point formatting, especially in hashing, money, and time code.
- **Strings.** Java: immutable UTF-16 `String`. Kotlin: immutable `String` (UTF-16 on the JVM). Length, indexing, slicing, and comparison can give different results for non-ASCII text, so test with accents, emoji, and mixed scripts.
- **Ordering.** Java: `HashMap` order is unspecified; `LinkedHashMap` keeps insertion order. Kotlin: `mutableMapOf` returns a `LinkedHashMap`, so insertion order is kept. Do not rely on iteration order unless the target guarantees it; sort explicitly where output order matters.

## Output format

Choose the shape that fits the request:

- **Converted code**: the Kotlin code in fenced blocks, with a short list of
  every place where behavior or structure intentionally differs.
- **Migration plan**: scope, strategy, ordered module list, dependency
  mapping table, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — Java to Kotlin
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

- Are the versions of Java and Kotlin stated or assumed?
- Does every hazard in the list above have a decision?
- Is each dependency mapped to a real, checked Kotlin equivalent or flagged?
- Do tests exist for the converted behavior, and do they pass in the target?
- Is the output idiomatic Kotlin, with Java patterns removed?
- Are intentional behavior differences listed?

## Common pitfalls

- **Transliterating syntax** and keeping Java structure and naming.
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

> Convert this Java module into Kotlin. It parses a CSV file, validates each
> row, and writes the valid rows to a database. Keep the same behavior for
> malformed rows and empty fields, tell me which libraries to use in Kotlin,
> and list every place where the two languages behave differently.

## Learn more

- Java: [https://dev.java/](https://dev.java/) for the official documentation.
- Kotlin: [https://kotlinlang.org/](https://kotlinlang.org/) for the official documentation.
- [[java-programming]] for Java.
- [[kotlin-programming]] for Kotlin.
- [[programming-from-kotlin-into-java]] for the reverse direction.
- [[refactoring]] for restructuring within one language.
- [[unit-testing]] and [[test-driven-development]] for tests.
- [[code-review-checklist]] for reviewing the result.
