---
name: programming-from-python-into-c
description: Use when asked to convert, port, migrate, or rewrite code from Python into C, including mapping types, error handling, memory, concurrency, libraries, and tests, while keeping behavior the same and the result idiomatic. Distinct from [[python-programming]] and [[c-programming]] (writing the language itself), [[programming-from-c-into-python]] (the reverse direction), [[refactoring]] (restructuring code within one language), and [[test-driven-development]] (writing new code test-first).
---

# Programming from Python into C

Convert Python code into C. The goal is **the same observable behavior in
idiomatic C**, not a line-by-line transliteration. A literal translation
usually compiles but keeps Python habits that C developers find hard to
read, maintain, and debug. The facts below summarize each language's usual
behavior; confirm details against the versions and toolchains in use (Python:
https://www.python.org/, C: https://www.open-std.org/jtc1/sc22/wg14/).

## Input required

- **The source code** and its entry points, with the Python version and build
  setup.
- **The target**: C version, runtime or platform, and style rules.
- **Scope**: a single function, a module, a library, or a whole application;
  one-time rewrite or gradual migration.
- **Behavior to preserve**: tests, specifications, performance targets, file
  and network formats, and public APIs.
- **Dependencies**: third-party libraries the source uses.

If details are missing, state assumptions or ask the questions below once,
then proceed.

## Questions to ask first

Ask in **one batch of at most five questions**, skipping any already answered:

1. What is being converted (size and purpose), and which Python and C
   versions apply?
2. Must the two versions run side by side during the migration, or is it a
   one-time cutover?
3. Which tests, specifications, or sample inputs and outputs define correct
   behavior?
4. Which libraries and platform services does the code depend on?
5. What matters most in the result: performance, readability, matching the old
   API, or minimal change?

## How the two languages differ

| Concept | Python | C |
|---|---|---|
| Paradigm | multi-paradigm; readable, indentation-based | procedural, close to the machine |
| Typing | dynamic, strong, with optional type hints | static, weak (implicit conversions) |
| Memory | a garbage collector | manual allocation and freeing |
| Abstraction | classes with multiple inheritance; duck typing | structs plus function pointers; no classes |
| Generics | none at runtime; type hints support generics for checkers | none; `void *`, macros, and limited `_Generic` |
| Absence | `None` | `NULL` pointers; dereferencing one is undefined behavior |
| Errors | exceptions | values: return codes and `errno` |
| Concurrency | threads (limited for CPU-bound work in standard CPython by the GIL), `asyncio`, and `multiprocessing` | POSIX threads or C11 threads, with atomics and explicit locking |
| Numbers | arbitrary-precision integers; `float` is 64-bit | signed overflow is undefined behavior; unsigned wraps; sizes of types vary by platform |
| Strings | immutable `str` of Unicode code points | null-terminated byte arrays; encoding is up to the program |
| Collections | `list`, `dict`, `set`, `tuple`, and comprehensions | raw arrays and manually managed buffers; no standard growable container |
| Testing | `pytest` or the built-in `unittest` | no standard framework (third-party options such as Unity or CMocka) |
| Build and packages | pip, PyPI, and pyproject.toml | Make or CMake, with a system package manager or vendored code |
| Naming | `snake_case` functions, `PascalCase` classes (PEP 8) | `snake_case` is common, but conventions vary by project |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   system, convert incrementally: keep both running, convert one module at a
   time behind a stable boundary (a library interface, a process boundary, or a
   network API), and retire the Python code last.
2. **Inventory the source.** List modules, public interfaces, dependencies,
   global state, I/O, configuration, and platform-specific behavior. Mark dead
   code and do not convert it.
3. **Pin behavior with tests first.** Run the existing Python tests and add
   characterization tests (recorded inputs and outputs) for anything
   untested. These tests are the definition of "done". See [[unit-testing]].
4. **Map dependencies.** For each Python library, choose a C standard
   library feature, a maintained C library, or a thin wrapper. Check
   licenses and maintenance status; do not assume an equivalent exists.
5. **Map types and data.** Define the C types for the main data
   structures first, including serialization formats, so that stored data and
   network messages stay compatible.
6. **Convert bottom-up.** Start with leaf modules that have few dependencies,
   then work toward the entry points. Convert tests alongside the code, in the
   target's testing style (no standard framework (third-party options such as Unity or CMocka)).
7. **Re-express idioms.** Replace Python patterns with the C ones: source
   collections (`list`, `dict`, `set`, `tuple`, and comprehensions) become target collections (raw arrays and manually managed buffers; no standard growable container), and naming
   follows C convention (`snake_case` is common, but conventions vary by project). Do not carry over workarounds for
   Python limitations that C does not have.
8. **Check the difference hazards** (next section) and handle each one
   deliberately.
9. **Verify by comparison.** Run the same inputs through both versions and
   diff the outputs, including error cases, edge cases, and large inputs. Then
   compare performance, memory use, startup time, and resource limits.
10. **Document and clean up.** Record intentional behavior changes, remove
    scaffolding and adapters, and update build, CI, and onboarding notes. See
    [[code-review-checklist]].

## Difference hazards

- **Memory.** The source relies on a garbage collector, so object lifetimes are implicit. Decide who owns each value, when it is released, and how reference cycles are avoided before writing C code (C uses manual allocation and freeing).
- **Types.** Python is dynamic and C is static. Infer concrete types from usage and tests, not from the widest possible type; turn ad hoc dictionaries, hashes, and tuples into named types; and decide how to model values that can have several shapes (C offers structs plus function pointers; no classes).
- **Conditions.** Python: truthiness: `0`, empty string, `None`, and empty collections are falsy. C: any scalar can be a condition (0 or null is false). Rewrite every condition explicitly so that zero, empty, and absent values keep their meaning.
- **Absence.** Python: `None`. C: `NULL` pointers; dereferencing one is undefined behavior. Map each use deliberately, and keep "absent" distinct from "empty" and "zero".
- **Errors.** The source uses exceptions that propagate implicitly; C uses values: return codes and `errno`. Make every failure path visible in signatures, handle or forward each one, and map exception types to error values.
- **Concurrency.** Python: threads (limited for CPU-bound work in standard CPython by the GIL), `asyncio`, and `multiprocessing`. C: POSIX threads or C11 threads, with atomics and explicit locking. Do not translate construct by construct; restate what must run in parallel, what must be ordered, and what state is shared, then express it with the target's model.
- **Numbers.** Python: arbitrary-precision integers; `float` is 64-bit. C: signed overflow is undefined behavior; unsigned wraps; sizes of types vary by platform. Check integer widths, overflow, division, rounding, and floating-point formatting, especially in hashing, money, and time code.
- **Strings.** Python: immutable `str` of Unicode code points. C: null-terminated byte arrays; encoding is up to the program. Length, indexing, slicing, and comparison can give different results for non-ASCII text, so test with accents, emoji, and mixed scripts.
- **Ordering.** Python: `dict` keeps insertion order; `set` order is unspecified. C: no standard hash container; order is whatever you build. Do not rely on iteration order unless the target guarantees it; sort explicitly where output order matters.

## Output format

Choose the shape that fits the request:

- **Converted code**: the C code in fenced blocks, with a short list of
  every place where behavior or structure intentionally differs.
- **Migration plan**: scope, strategy, ordered module list, dependency
  mapping table, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — Python to C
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
  whether a C feature or library exists, say so and point to the official
  documentation.
- **Keep data compatible**: file formats, database schemas, and wire
  protocols must not change by accident.
- **Flag what cannot be verified** (platform behavior, performance, undefined
  behavior in the source) instead of guessing.

## Self-check before answering

- Are the versions of Python and C stated or assumed?
- Does every hazard in the list above have a decision?
- Is each dependency mapped to a real, checked C equivalent or flagged?
- Do tests exist for the converted behavior, and do they pass in the target?
- Is the output idiomatic C, with Python patterns removed?
- Are intentional behavior differences listed?

## Common pitfalls

- **Transliterating syntax** and keeping Python structure and naming.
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

> Convert this Python module into C. It parses a CSV file, validates each
> row, and writes the valid rows to a database. Keep the same behavior for
> malformed rows and empty fields, tell me which libraries to use in C,
> and list every place where the two languages behave differently.

## Learn more

- Python: [https://www.python.org/](https://www.python.org/) for the official documentation.
- C: [https://www.open-std.org/jtc1/sc22/wg14/](https://www.open-std.org/jtc1/sc22/wg14/) for the official documentation.
- [[python-programming]] for Python.
- [[c-programming]] for C.
- [[programming-from-c-into-python]] for the reverse direction.
- [[refactoring]] for restructuring within one language.
- [[unit-testing]] and [[test-driven-development]] for tests.
- [[code-review-checklist]] for reviewing the result.
