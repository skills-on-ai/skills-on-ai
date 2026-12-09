---
name: programming-from-go-into-python
description: Use when asked to convert, port, migrate, or rewrite code from Go into Python, including mapping types, error handling, memory, concurrency, libraries, and tests, while keeping behavior the same and the result idiomatic. Distinct from [[go-programming]] and [[python-programming]] (writing the language itself), [[programming-from-python-into-go]] (the reverse direction), [[refactoring]] (restructuring code within one language), and [[test-driven-development]] (writing new code test-first).
---

# Programming from Go into Python

Convert Go code into Python. The goal is **the same observable behavior in
idiomatic Python**, not a line-by-line transliteration. A literal translation
usually compiles but keeps Go habits that Python developers find hard to
read, maintain, and debug. The facts below summarize each language's usual
behavior; confirm details against the versions and toolchains in use (Go:
https://go.dev/, Python: https://www.python.org/).

## Input required

- **The source code** and its entry points, with the Go version and build
  setup.
- **The target**: Python version, runtime or platform, and style rules.
- **Scope**: a single function, a module, a library, or a whole application;
  one-time rewrite or gradual migration.
- **Behavior to preserve**: tests, specifications, performance targets, file
  and network formats, and public APIs.
- **Dependencies**: third-party libraries the source uses.

If details are missing, state assumptions or ask the questions below once,
then proceed.

## Questions to ask first

Ask in **one batch of at most five questions**, skipping any already answered:

1. What is being converted (size and purpose), and which Go and Python
   versions apply?
2. Must the two versions run side by side during the migration, or is it a
   one-time cutover?
3. Which tests, specifications, or sample inputs and outputs define correct
   behavior?
4. Which libraries and platform services does the code depend on?
5. What matters most in the result: performance, readability, matching the old
   API, or minimal change?

## How the two languages differ

| Concept | Go | Python |
|---|---|---|
| Paradigm | procedural and concurrent; small language with structs and interfaces | multi-paradigm; readable, indentation-based |
| Typing | static, with structural interfaces | dynamic, strong, with optional type hints |
| Memory | a garbage collector | a garbage collector |
| Abstraction | implicitly satisfied interfaces and struct embedding (no inheritance) | classes with multiple inheritance; duck typing |
| Generics | type parameters (since Go 1.18) | none at runtime; type hints support generics for checkers |
| Absence | `nil` for pointers, slices, maps, channels, functions, and interfaces; every type has a usable zero value | `None` |
| Errors | values: functions return an `error` as the last result; `panic` for unrecoverable bugs | exceptions |
| Concurrency | goroutines and channels, with `sync` primitives and `context` for cancellation | threads (limited for CPU-bound work in standard CPython by the GIL), `asyncio`, and `multiprocessing` |
| Numbers | fixed-width integers that wrap on overflow | arbitrary-precision integers; `float` is 64-bit |
| Strings | immutable UTF-8 byte strings; `range` yields runes (code points) | immutable `str` of Unicode code points |
| Collections | slices and maps; arrays are fixed-size values | `list`, `dict`, `set`, `tuple`, and comprehensions |
| Testing | `testing` package run by `go test` | `pytest` or the built-in `unittest` |
| Build and packages | Go modules | pip, PyPI, and pyproject.toml |
| Naming | `MixedCaps`; a capital first letter exports the name | `snake_case` functions, `PascalCase` classes (PEP 8) |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   system, convert incrementally: keep both running, convert one module at a
   time behind a stable boundary (a library interface, a process boundary, or a
   network API), and retire the Go code last.
2. **Inventory the source.** List modules, public interfaces, dependencies,
   global state, I/O, configuration, and platform-specific behavior. Mark dead
   code and do not convert it.
3. **Pin behavior with tests first.** Run the existing Go tests and add
   characterization tests (recorded inputs and outputs) for anything
   untested. These tests are the definition of "done". See [[unit-testing]].
4. **Map dependencies.** For each Go library, choose a Python standard
   library feature, a maintained Python library, or a thin wrapper. Check
   licenses and maintenance status; do not assume an equivalent exists.
5. **Map types and data.** Define the Python types for the main data
   structures first, including serialization formats, so that stored data and
   network messages stay compatible.
6. **Convert bottom-up.** Start with leaf modules that have few dependencies,
   then work toward the entry points. Convert tests alongside the code, in the
   target's testing style (`pytest` or the built-in `unittest`).
7. **Re-express idioms.** Replace Go patterns with the Python ones: source
   collections (slices and maps; arrays are fixed-size values) become target collections (`list`, `dict`, `set`, `tuple`, and comprehensions), and naming
   follows Python convention (`snake_case` functions, `PascalCase` classes (PEP 8)). Do not carry over workarounds for
   Go limitations that Python does not have.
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
- **Types.** Go is static and Python is dynamic. The compiler no longer enforces the contracts, so keep them as tests, documentation, and type hints.
- **Conditions.** Go: conditions must be `bool`. Python: truthiness: `0`, empty string, `None`, and empty collections are falsy. Rewrite every condition explicitly so that zero, empty, and absent values keep their meaning.
- **Absence.** Go: `nil` for pointers, slices, maps, channels, functions, and interfaces; every type has a usable zero value. Python: `None`. Map each use deliberately, and keep "absent" distinct from "empty" and "zero".
- **Errors.** The source returns errors as values (values: functions return an `error` as the last result; `panic` for unrecoverable bugs); Python uses exceptions. Convert to exceptions only at points where the caller can recover, and make sure no error value is silently ignored in the process.
- **Concurrency.** Go: goroutines and channels, with `sync` primitives and `context` for cancellation. Python: threads (limited for CPU-bound work in standard CPython by the GIL), `asyncio`, and `multiprocessing`. Do not translate construct by construct; restate what must run in parallel, what must be ordered, and what state is shared, then express it with the target's model.
- **Numbers.** Go: fixed-width integers that wrap on overflow. Python: arbitrary-precision integers; `float` is 64-bit. Check integer widths, overflow, division, rounding, and floating-point formatting, especially in hashing, money, and time code.
- **Strings.** Go: immutable UTF-8 byte strings; `range` yields runes (code points). Python: immutable `str` of Unicode code points. Length, indexing, slicing, and comparison can give different results for non-ASCII text, so test with accents, emoji, and mixed scripts.
- **Ordering.** Go: map iteration order is deliberately randomized. Python: `dict` keeps insertion order; `set` order is unspecified. Do not rely on iteration order unless the target guarantees it; sort explicitly where output order matters.

## Output format

Choose the shape that fits the request:

- **Converted code**: the Python code in fenced blocks, with a short list of
  every place where behavior or structure intentionally differs.
- **Migration plan**: scope, strategy, ordered module list, dependency
  mapping table, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — Go to Python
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
  whether a Python feature or library exists, say so and point to the official
  documentation.
- **Keep data compatible**: file formats, database schemas, and wire
  protocols must not change by accident.
- **Flag what cannot be verified** (platform behavior, performance, undefined
  behavior in the source) instead of guessing.

## Self-check before answering

- Are the versions of Go and Python stated or assumed?
- Does every hazard in the list above have a decision?
- Is each dependency mapped to a real, checked Python equivalent or flagged?
- Do tests exist for the converted behavior, and do they pass in the target?
- Is the output idiomatic Python, with Go patterns removed?
- Are intentional behavior differences listed?

## Common pitfalls

- **Transliterating syntax** and keeping Go structure and naming.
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

> Convert this Go module into Python. It parses a CSV file, validates each
> row, and writes the valid rows to a database. Keep the same behavior for
> malformed rows and empty fields, tell me which libraries to use in Python,
> and list every place where the two languages behave differently.

## Learn more

- Go: [https://go.dev/](https://go.dev/) for the official documentation.
- Python: [https://www.python.org/](https://www.python.org/) for the official documentation.
- [[go-programming]] for Go.
- [[python-programming]] for Python.
- [[programming-from-python-into-go]] for the reverse direction.
- [[refactoring]] for restructuring within one language.
- [[unit-testing]] and [[test-driven-development]] for tests.
- [[code-review-checklist]] for reviewing the result.
