---
name: programming-from-c-into-zig
description: Use when asked to convert, port, migrate, or rewrite code from C into Zig, including mapping types, error handling, memory, concurrency, libraries, and tests, while keeping behavior the same and the result idiomatic. Distinct from [[c-programming]] and [[zig-programming]] (writing the language itself), [[programming-from-zig-into-c]] (the reverse direction), [[refactoring]] (restructuring code within one language), and [[test-driven-development]] (writing new code test-first).
---

# Programming from C into Zig

Convert C code into Zig. The goal is **the same observable behavior in
idiomatic Zig**, not a line-by-line transliteration. A literal translation
usually compiles but keeps C habits that Zig developers find hard to
read, maintain, and debug. The facts below summarize each language's usual
behavior; confirm details against the versions and toolchains in use (C:
https://www.open-std.org/jtc1/sc22/wg14/, Zig: https://ziglang.org/).

## Pair-specific notes

Zig can import C headers (`@cImport`), translate C to Zig (`zig translate-c`), and compile C sources through its build system, so convert incrementally and keep the C code linking during the migration.

## Input required

- **The source code** and its entry points, with the C version and build
  setup.
- **The target**: Zig version, runtime or platform, and style rules.
- **Scope**: a single function, a module, a library, or a whole application;
  one-time rewrite or gradual migration.
- **Behavior to preserve**: tests, specifications, performance targets, file
  and network formats, and public APIs.
- **Dependencies**: third-party libraries the source uses.

If details are missing, state assumptions or ask the questions below once,
then proceed.

## Questions to ask first

Ask in **one batch of at most five questions**, skipping any already answered:

1. What is being converted (size and purpose), and which C and Zig
   versions apply?
2. Must the two versions run side by side during the migration, or is it a
   one-time cutover?
3. Which tests, specifications, or sample inputs and outputs define correct
   behavior?
4. Which libraries and platform services does the code depend on?
5. What matters most in the result: performance, readability, matching the old
   API, or minimal change?

## How the two languages differ

| Concept | C | Zig |
|---|---|---|
| Paradigm | procedural, close to the machine | procedural, close to the machine, with compile-time execution |
| Typing | static, weak (implicit conversions) | static, nominal |
| Memory | manual allocation and freeing | manual allocation and freeing |
| Abstraction | structs plus function pointers; no classes | structs, tagged unions, and compile-time duck typing; no inheritance |
| Generics | none; `void *`, macros, and limited `_Generic` | `comptime` parameters and types |
| Absence | `NULL` pointers; dereferencing one is undefined behavior | no null pointers by default; absence is an optional (`?T`) |
| Errors | values: return codes and `errno` | values: error unions (`!T`) with `try`, `catch`, and `errdefer` |
| Concurrency | POSIX threads or C11 threads, with atomics and explicit locking | threads in the standard library; check the current release for async support |
| Numbers | signed overflow is undefined behavior; unsigned wraps; sizes of types vary by platform | overflow is detected illegal behavior in safe build modes; wrapping operators (`+%`) are explicit |
| Strings | null-terminated byte arrays; encoding is up to the program | byte slices (`[]const u8`); UTF-8 by convention |
| Collections | raw arrays and manually managed buffers; no standard growable container | standard-library containers such as `ArrayList` and `HashMap`, with the allocator passed explicitly |
| Testing | no standard framework (third-party options such as Unity or CMocka) | built-in `test` blocks run by `zig test` |
| Build and packages | Make or CMake, with a system package manager or vendored code | `build.zig` and `build.zig.zon` |
| Naming | `snake_case` is common, but conventions vary by project | `camelCase` functions, `snake_case` variables, `TitleCase` types |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   system, convert incrementally: keep both running, convert one module at a
   time behind a stable boundary (a library interface, a process boundary, or a
   network API), and retire the C code last.
2. **Inventory the source.** List modules, public interfaces, dependencies,
   global state, I/O, configuration, and platform-specific behavior. Mark dead
   code and do not convert it.
3. **Pin behavior with tests first.** Run the existing C tests and add
   characterization tests (recorded inputs and outputs) for anything
   untested. These tests are the definition of "done". See [[unit-testing]].
4. **Map dependencies.** For each C library, choose a Zig standard
   library feature, a maintained Zig library, or a thin wrapper. Check
   licenses and maintenance status; do not assume an equivalent exists.
5. **Map types and data.** Define the Zig types for the main data
   structures first, including serialization formats, so that stored data and
   network messages stay compatible.
6. **Convert bottom-up.** Start with leaf modules that have few dependencies,
   then work toward the entry points. Convert tests alongside the code, in the
   target's testing style (built-in `test` blocks run by `zig test`).
7. **Re-express idioms.** Replace C patterns with the Zig ones: source
   collections (raw arrays and manually managed buffers; no standard growable container) become target collections (standard-library containers such as `ArrayList` and `HashMap`, with the allocator passed explicitly), and naming
   follows Zig convention (`camelCase` functions, `snake_case` variables, `TitleCase` types). Do not carry over workarounds for
   C limitations that Zig does not have.
8. **Check the difference hazards** (next section) and handle each one
   deliberately.
9. **Verify by comparison.** Run the same inputs through both versions and
   diff the outputs, including error cases, edge cases, and large inputs. Then
   compare performance, memory use, startup time, and resource limits.
10. **Document and clean up.** Record intentional behavior changes, remove
    scaffolding and adapters, and update build, CI, and onboarding notes. See
    [[code-review-checklist]].

## Difference hazards

- **Memory.** Both languages use manual allocation and freeing, so ownership design often carries over, but check allocator, lifetime, and aliasing rules, which differ in detail.
- **Types.** Both are static, but C is static, weak (implicit conversions) and Zig is static, nominal. Map type by type, and check generics (none; `void *`, macros, and limited `_Generic` versus `comptime` parameters and types), subtyping, and implicit conversions.
- **Conditions.** C: any scalar can be a condition (0 or null is false). Zig: conditions must be `bool`. Rewrite every condition explicitly so that zero, empty, and absent values keep their meaning.
- **Absence.** The source represents absence as `NULL` pointers; dereferencing one is undefined behavior. In Zig, absence is part of the type (no null pointers by default; absence is an optional (`?T`)), so audit each null check and make "may be absent" explicit in signatures.
- **Errors.** C: values: return codes and `errno`. Zig: values: error unions (`!T`) with `try`, `catch`, and `errdefer`. Keep the same failure contract: which errors callers can see, and which are bugs.
- **Concurrency.** C: POSIX threads or C11 threads, with atomics and explicit locking. Zig: threads in the standard library; check the current release for async support. Do not translate construct by construct; restate what must run in parallel, what must be ordered, and what state is shared, then express it with the target's model.
- **Numbers.** C: signed overflow is undefined behavior; unsigned wraps; sizes of types vary by platform. Zig: overflow is detected illegal behavior in safe build modes; wrapping operators (`+%`) are explicit. Check integer widths, overflow, division, rounding, and floating-point formatting, especially in hashing, money, and time code.
- **Strings.** C: null-terminated byte arrays; encoding is up to the program. Zig: byte slices (`[]const u8`); UTF-8 by convention. Length, indexing, slicing, and comparison can give different results for non-ASCII text, so test with accents, emoji, and mixed scripts.
- **Ordering.** C: no standard hash container; order is whatever you build. Zig: `HashMap` order is unspecified. Do not rely on iteration order unless the target guarantees it; sort explicitly where output order matters.

## Output format

Choose the shape that fits the request:

- **Converted code**: the Zig code in fenced blocks, with a short list of
  every place where behavior or structure intentionally differs.
- **Migration plan**: scope, strategy, ordered module list, dependency
  mapping table, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — C to Zig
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
  whether a Zig feature or library exists, say so and point to the official
  documentation.
- **Keep data compatible**: file formats, database schemas, and wire
  protocols must not change by accident.
- **Flag what cannot be verified** (platform behavior, performance, undefined
  behavior in the source) instead of guessing.

## Self-check before answering

- Are the versions of C and Zig stated or assumed?
- Does every hazard in the list above have a decision?
- Is each dependency mapped to a real, checked Zig equivalent or flagged?
- Do tests exist for the converted behavior, and do they pass in the target?
- Is the output idiomatic Zig, with C patterns removed?
- Are intentional behavior differences listed?

## Common pitfalls

- **Transliterating syntax** and keeping C structure and naming.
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

> Convert this C module into Zig. It parses a CSV file, validates each
> row, and writes the valid rows to a database. Keep the same behavior for
> malformed rows and empty fields, tell me which libraries to use in Zig,
> and list every place where the two languages behave differently.

## Learn more

- C: [https://www.open-std.org/jtc1/sc22/wg14/](https://www.open-std.org/jtc1/sc22/wg14/) for the official documentation.
- Zig: [https://ziglang.org/](https://ziglang.org/) for the official documentation.
- [[c-programming]] for C.
- [[zig-programming]] for Zig.
- [[programming-from-zig-into-c]] for the reverse direction.
- [[refactoring]] for restructuring within one language.
- [[unit-testing]] and [[test-driven-development]] for tests.
- [[code-review-checklist]] for reviewing the result.
