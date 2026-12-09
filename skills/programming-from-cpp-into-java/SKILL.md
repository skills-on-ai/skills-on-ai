---
name: programming-from-cpp-into-java
description: Use when asked to convert, port, migrate, or rewrite code from C++ into Java, including mapping types, error handling, memory, concurrency, libraries, and tests, while keeping behavior the same and the result idiomatic. Distinct from [[c-plus-plus-programming]] and [[java-programming]] (writing the language itself), [[programming-from-java-into-cpp]] (the reverse direction), [[refactoring]] (restructuring code within one language), and [[test-driven-development]] (writing new code test-first).
---

# Programming from C++ into Java

Convert C++ code into Java. The goal is **the same observable behavior in
idiomatic Java**, not a line-by-line transliteration. A literal translation
usually compiles but keeps C++ habits that Java developers find hard to
read, maintain, and debug. The facts below summarize each language's usual
behavior; confirm details against the versions and toolchains in use (C++:
https://isocpp.org/, Java: https://dev.java/).

## Input required

- **The source code** and its entry points, with the C++ version and build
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

1. What is being converted (size and purpose), and which C++ and Java
   versions apply?
2. Must the two versions run side by side during the migration, or is it a
   one-time cutover?
3. Which tests, specifications, or sample inputs and outputs define correct
   behavior?
4. Which libraries and platform services does the code depend on?
5. What matters most in the result: performance, readability, matching the old
   API, or minimal change?

## How the two languages differ

| Concept | C++ | Java |
|---|---|---|
| Paradigm | multi-paradigm: procedural, object-oriented, and generic | class-based object-oriented, with lambdas and streams |
| Typing | static, nominal, with `auto` inference | static, nominal |
| Memory | RAII (constructors, destructors, and smart pointers) | a garbage collector |
| Abstraction | classes with multiple inheritance, virtual functions, and templates | classes, interfaces, abstract classes, and single inheritance; records and sealed types in recent versions |
| Generics | templates, resolved at compile time (concepts since C++20) | generics with type erasure at runtime |
| Absence | `nullptr`; references cannot be null; `std::optional` for optional values | `null` for any reference; `Optional` is a library convention |
| Errors | exceptions are the standard mechanism, though many codebases use error codes or `std::expected` (C++23) | exceptions, both checked and unchecked |
| Concurrency | `std::thread`, `std::async`, atomics, mutexes, and coroutines (C++20) | threads, executors, `CompletableFuture`, and virtual threads in recent versions |
| Numbers | signed overflow is undefined behavior; unsigned wraps | fixed-width integers that wrap on overflow; `BigInteger` for arbitrary size |
| Strings | `std::string` holds bytes; encoding is up to the program | immutable UTF-16 `String` |
| Collections | `std::vector`, `std::unordered_map`, `std::map`, and algorithms over iterators | `ArrayList`, `HashMap`, `HashSet`, and the streams API |
| Testing | GoogleTest or Catch2 (third party) | JUnit |
| Build and packages | CMake, with Conan or vcpkg for packages | Maven or Gradle, with Maven Central |
| Naming | varies by project; the standard library uses `snake_case` | `camelCase` methods, `PascalCase` classes |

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
4. **Map dependencies.** For each C++ library, choose a Java standard
   library feature, a maintained Java library, or a thin wrapper. Check
   licenses and maintenance status; do not assume an equivalent exists.
5. **Map types and data.** Define the Java types for the main data
   structures first, including serialization formats, so that stored data and
   network messages stay compatible.
6. **Convert bottom-up.** Start with leaf modules that have few dependencies,
   then work toward the entry points. Convert tests alongside the code, in the
   target's testing style (JUnit).
7. **Re-express idioms.** Replace C++ patterns with the Java ones: source
   collections (`std::vector`, `std::unordered_map`, `std::map`, and algorithms over iterators) become target collections (`ArrayList`, `HashMap`, `HashSet`, and the streams API), and naming
   follows Java convention (`camelCase` methods, `PascalCase` classes). Do not carry over workarounds for
   C++ limitations that Java does not have.
8. **Check the difference hazards** (next section) and handle each one
   deliberately.
9. **Verify by comparison.** Run the same inputs through both versions and
   diff the outputs, including error cases, edge cases, and large inputs. Then
   compare performance, memory use, startup time, and resource limits.
10. **Document and clean up.** Record intentional behavior changes, remove
    scaffolding and adapters, and update build, CI, and onboarding notes. See
    [[code-review-checklist]].

## Difference hazards

- **Memory.** The source uses RAII (constructors, destructors, and smart pointers). Remove explicit frees and destructors, but keep timely cleanup of files, sockets, locks, and handles: a garbage collector runs finalizers at unpredictable times, so use Java's resource-closing construct instead.
- **Types.** Both are static, but C++ is static, nominal, with `auto` inference and Java is static, nominal. Map type by type, and check generics (templates, resolved at compile time (concepts since C++20) versus generics with type erasure at runtime), subtyping, and implicit conversions.
- **Conditions.** C++: numbers and pointers convert to `bool` implicitly. Java: conditions must be `boolean`. Rewrite every condition explicitly so that zero, empty, and absent values keep their meaning.
- **Absence.** C++: `nullptr`; references cannot be null; `std::optional` for optional values. Java: `null` for any reference; `Optional` is a library convention. Map each use deliberately, and keep "absent" distinct from "empty" and "zero".
- **Errors.** C++: exceptions are the standard mechanism, though many codebases use error codes or `std::expected` (C++23). Java: exceptions, both checked and unchecked. Keep the same failure contract: which errors callers can see, and which are bugs.
- **Concurrency.** C++: `std::thread`, `std::async`, atomics, mutexes, and coroutines (C++20). Java: threads, executors, `CompletableFuture`, and virtual threads in recent versions. Do not translate construct by construct; restate what must run in parallel, what must be ordered, and what state is shared, then express it with the target's model.
- **Numbers.** C++: signed overflow is undefined behavior; unsigned wraps. Java: fixed-width integers that wrap on overflow; `BigInteger` for arbitrary size. Check integer widths, overflow, division, rounding, and floating-point formatting, especially in hashing, money, and time code.
- **Strings.** C++: `std::string` holds bytes; encoding is up to the program. Java: immutable UTF-16 `String`. Length, indexing, slicing, and comparison can give different results for non-ASCII text, so test with accents, emoji, and mixed scripts.
- **Ordering.** C++: `std::unordered_map` order is unspecified; `std::map` is sorted. Java: `HashMap` order is unspecified; `LinkedHashMap` keeps insertion order. Do not rely on iteration order unless the target guarantees it; sort explicitly where output order matters.

## Output format

Choose the shape that fits the request:

- **Converted code**: the Java code in fenced blocks, with a short list of
  every place where behavior or structure intentionally differs.
- **Migration plan**: scope, strategy, ordered module list, dependency
  mapping table, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — C++ to Java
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

- Are the versions of C++ and Java stated or assumed?
- Does every hazard in the list above have a decision?
- Is each dependency mapped to a real, checked Java equivalent or flagged?
- Do tests exist for the converted behavior, and do they pass in the target?
- Is the output idiomatic Java, with C++ patterns removed?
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

> Convert this C++ module into Java. It parses a CSV file, validates each
> row, and writes the valid rows to a database. Keep the same behavior for
> malformed rows and empty fields, tell me which libraries to use in Java,
> and list every place where the two languages behave differently.

## Learn more

- C++: [https://isocpp.org/](https://isocpp.org/) for the official documentation.
- Java: [https://dev.java/](https://dev.java/) for the official documentation.
- [[c-plus-plus-programming]] for C++.
- [[java-programming]] for Java.
- [[programming-from-java-into-cpp]] for the reverse direction.
- [[refactoring]] for restructuring within one language.
- [[unit-testing]] and [[test-driven-development]] for tests.
- [[code-review-checklist]] for reviewing the result.
