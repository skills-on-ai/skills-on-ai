---
name: programming-from-delphi-into-java
description: Use when asked to convert, port, migrate, or rewrite code from Delphi into Java, including mapping types, error handling, memory, concurrency, libraries, and tests, while keeping behavior the same and the result idiomatic. Distinct from [[delphi-programming]] and [[java-programming]] (writing the language itself), [[programming-from-java-into-delphi]] (the reverse direction), [[refactoring]] (restructuring code within one language), and [[test-driven-development]] (writing new code test-first).
---

# Programming from Delphi into Java

Convert Delphi code into Java. The goal is **the same observable behavior in
idiomatic Java**, not a line-by-line transliteration. A literal translation
usually compiles but keeps Delphi habits that Java developers find hard to
read, maintain, and debug. The facts below summarize each language's usual
behavior; confirm details against the versions and toolchains in use (Delphi:
https://docwiki.embarcadero.com/, Java: https://dev.java/).

## Input required

- **The source code** and its entry points, with the Delphi version and build
  setup.
- **The target**: Java version, runtime or platform, and style rules.
- **Scope**: a single function, a module, a library, or a whole application;
  one-time rewrite or gradual migration.
- **Behavior to preserve**: tests, specifications, performance targets, file
  and network formats, and public APIs.
- **Dependencies**: third-party libraries the source uses.

If details are missing, state assumptions or ask the questions below once,
then proceed.

## Questions to ask first

Ask in **one batch of at most five questions**, skipping any already answered:

1. What is being converted (size and purpose), and which Delphi and Java
   versions apply?
2. Must the two versions run side by side during the migration, or is it a
   one-time cutover?
3. Which tests, specifications, or sample inputs and outputs define correct
   behavior?
4. Which libraries and platform services does the code depend on?
5. What matters most in the result: performance, readability, matching the old
   API, or minimal change?

## How the two languages differ

| Concept | Delphi | Java |
|---|---|---|
| Paradigm | Object Pascal: object-oriented and component-based, with a visual form designer | class-based object-oriented, with lambdas and streams |
| Typing | static, nominal | static, nominal |
| Memory | manual allocation and freeing | a garbage collector |
| Abstraction | classes with single inheritance, interfaces, and records | classes, interfaces, abstract classes, and single inheritance; records and sealed types in recent versions |
| Generics | generics (since Delphi 2009) | generics with type erasure at runtime |
| Absence | `nil` for object and pointer references | `null` for any reference; `Optional` is a library convention |
| Errors | exceptions with `try`/`except`/`finally` | exceptions, both checked and unchecked |
| Concurrency | `TThread`, the Parallel Programming Library (`TTask`), and the UI main thread | threads, executors, `CompletableFuture`, and virtual threads in recent versions |
| Numbers | fixed-width integers; overflow checking is a compiler option, off by default | fixed-width integers that wrap on overflow; `BigInteger` for arbitrary size |
| Strings | UTF-16 `string`, indexed from 1 in classic code | immutable UTF-16 `String` |
| Collections | `TList<T>`, `TDictionary<K,V>`, and arrays | `ArrayList`, `HashMap`, `HashSet`, and the streams API |
| Testing | DUnitX | JUnit |
| Build and packages | RAD Studio, MSBuild, and the GetIt package manager | Maven or Gradle, with Maven Central |
| Naming | `PascalCase`, with a `T` prefix on types and `F` on fields | `camelCase` methods, `PascalCase` classes |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   system, convert incrementally: keep both running, convert one module at a
   time behind a stable boundary (a library interface, a process boundary, or a
   network API), and retire the Delphi code last.
2. **Inventory the source.** List modules, public interfaces, dependencies,
   global state, I/O, configuration, and platform-specific behavior. Mark dead
   code and do not convert it.
3. **Pin behavior with tests first.** Run the existing Delphi tests and add
   characterization tests (recorded inputs and outputs) for anything
   untested. These tests are the definition of "done". See [[unit-testing]].
4. **Map dependencies.** For each Delphi library, choose a Java standard
   library feature, a maintained Java library, or a thin wrapper. Check
   licenses and maintenance status; do not assume an equivalent exists.
5. **Map types and data.** Define the Java types for the main data
   structures first, including serialization formats, so that stored data and
   network messages stay compatible.
6. **Convert bottom-up.** Start with leaf modules that have few dependencies,
   then work toward the entry points. Convert tests alongside the code, in the
   target's testing style (JUnit).
7. **Re-express idioms.** Replace Delphi patterns with the Java ones: source
   collections (`TList<T>`, `TDictionary<K,V>`, and arrays) become target collections (`ArrayList`, `HashMap`, `HashSet`, and the streams API), and naming
   follows Java convention (`camelCase` methods, `PascalCase` classes). Do not carry over workarounds for
   Delphi limitations that Java does not have.
8. **Check the difference hazards** (next section) and handle each one
   deliberately.
9. **Verify by comparison.** Run the same inputs through both versions and
   diff the outputs, including error cases, edge cases, and large inputs. Then
   compare performance, memory use, startup time, and resource limits.
10. **Document and clean up.** Record intentional behavior changes, remove
    scaffolding and adapters, and update build, CI, and onboarding notes. See
    [[code-review-checklist]].

## Difference hazards

- **Memory.** The source uses manual allocation and freeing. Remove explicit frees and destructors, but keep timely cleanup of files, sockets, locks, and handles: a garbage collector runs finalizers at unpredictable times, so use Java's resource-closing construct instead.
- **Types.** Both are static, but Delphi is static, nominal and Java is static, nominal. Map type by type, and check generics (generics (since Delphi 2009) versus generics with type erasure at runtime), subtyping, and implicit conversions.
- **Conditions.** Delphi: conditions must be `Boolean`. Java: conditions must be `boolean`. Rewrite every condition explicitly so that zero, empty, and absent values keep their meaning.
- **Absence.** Delphi: `nil` for object and pointer references. Java: `null` for any reference; `Optional` is a library convention. Map each use deliberately, and keep "absent" distinct from "empty" and "zero".
- **Errors.** Delphi: exceptions with `try`/`except`/`finally`. Java: exceptions, both checked and unchecked. Keep the same failure contract: which errors callers can see, and which are bugs.
- **Concurrency.** Delphi: `TThread`, the Parallel Programming Library (`TTask`), and the UI main thread. Java: threads, executors, `CompletableFuture`, and virtual threads in recent versions. Do not translate construct by construct; restate what must run in parallel, what must be ordered, and what state is shared, then express it with the target's model.
- **Numbers.** Delphi: fixed-width integers; overflow checking is a compiler option, off by default. Java: fixed-width integers that wrap on overflow; `BigInteger` for arbitrary size. Check integer widths, overflow, division, rounding, and floating-point formatting, especially in hashing, money, and time code.
- **Strings.** Delphi: UTF-16 `string`, indexed from 1 in classic code. Java: immutable UTF-16 `String`. Length, indexing, slicing, and comparison can give different results for non-ASCII text, so test with accents, emoji, and mixed scripts.
- **Ordering.** Delphi: `TDictionary` order is not guaranteed. Java: `HashMap` order is unspecified; `LinkedHashMap` keeps insertion order. Do not rely on iteration order unless the target guarantees it; sort explicitly where output order matters.
- **Indexing.** Delphi string indexing is 1-based in typical code and Java is 0-based. Adjust every index, slice bound, and loop limit.
- **UI.** If the Delphi code includes VCL or FireMonkey forms, the UI framework is a separate decision. Separate business logic from form code first, and convert the logic before the screens.

## Output format

Choose the shape that fits the request:

- **Converted code**: the Java code in fenced blocks, with a short list of
  every place where behavior or structure intentionally differs.
- **Migration plan**: scope, strategy, ordered module list, dependency
  mapping table, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — Delphi to Java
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
  whether a Java feature or library exists, say so and point to the official
  documentation.
- **Keep data compatible**: file formats, database schemas, and wire
  protocols must not change by accident.
- **Flag what cannot be verified** (platform behavior, performance, undefined
  behavior in the source) instead of guessing.

## Self-check before answering

- Are the versions of Delphi and Java stated or assumed?
- Does every hazard in the list above have a decision?
- Is each dependency mapped to a real, checked Java equivalent or flagged?
- Do tests exist for the converted behavior, and do they pass in the target?
- Is the output idiomatic Java, with Delphi patterns removed?
- Are intentional behavior differences listed?

## Common pitfalls

- **Transliterating syntax** and keeping Delphi structure and naming.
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

> Convert this Delphi module into Java. It parses a CSV file, validates each
> row, and writes the valid rows to a database. Keep the same behavior for
> malformed rows and empty fields, tell me which libraries to use in Java,
> and list every place where the two languages behave differently.

## Learn more

- Delphi: [https://docwiki.embarcadero.com/](https://docwiki.embarcadero.com/) for the official documentation.
- Java: [https://dev.java/](https://dev.java/) for the official documentation.
- [[delphi-programming]] for Delphi.
- [[java-programming]] for Java.
- [[programming-from-java-into-delphi]] for the reverse direction.
- [[refactoring]] for restructuring within one language.
- [[unit-testing]] and [[test-driven-development]] for tests.
- [[code-review-checklist]] for reviewing the result.
