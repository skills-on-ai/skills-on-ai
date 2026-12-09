---
name: programming-from-rust-into-ruby
description: Use when asked to convert, port, migrate, or rewrite code from Rust into Ruby, including mapping types, error handling, memory, concurrency, libraries, and tests, while keeping behavior the same and the result idiomatic. Distinct from [[rust-programming]] and [[ruby-programming]] (writing the language itself), [[programming-from-ruby-into-rust]] (the reverse direction), [[refactoring]] (restructuring code within one language), and [[test-driven-development]] (writing new code test-first).
---

# Programming from Rust into Ruby

Convert Rust code into Ruby. The goal is **the same observable behavior in
idiomatic Ruby**, not a line-by-line transliteration. A literal translation
usually compiles but keeps Rust habits that Ruby developers find hard to
read, maintain, and debug. The facts below summarize each language's usual
behavior; confirm details against the versions and toolchains in use (Rust:
https://www.rust-lang.org/, Ruby: https://www.ruby-lang.org/).

## Input required

- **The source code** and its entry points, with the Rust version and build
  setup.
- **The target**: Ruby version, runtime or platform, and style rules.
- **Scope**: a single function, a module, a library, or a whole application;
  one-time rewrite or gradual migration.
- **Behavior to preserve**: tests, specifications, performance targets, file
  and network formats, and public APIs.
- **Dependencies**: third-party libraries the source uses.

If details are missing, state assumptions or ask the questions below once,
then proceed.

## Questions to ask first

Ask in **one batch of at most five questions**, skipping any already answered:

1. What is being converted (size and purpose), and which Rust and Ruby
   versions apply?
2. Must the two versions run side by side during the migration, or is it a
   one-time cutover?
3. Which tests, specifications, or sample inputs and outputs define correct
   behavior?
4. Which libraries and platform services does the code depend on?
5. What matters most in the result: performance, readability, matching the old
   API, or minimal change?

## How the two languages differ

| Concept | Rust | Ruby |
|---|---|---|
| Paradigm | multi-paradigm; traits and enums instead of inheritance | object-oriented, where everything is an object, with blocks |
| Typing | static, nominal, with local inference | dynamic, strong, duck typing |
| Memory | compile-time ownership and borrowing | a garbage collector |
| Abstraction | traits and enums (no class inheritance) | classes with single inheritance and mixin modules; duck typing |
| Generics | generics with trait bounds, monomorphized at compile time | none (dynamic) |
| Absence | no null; absence is `Option<T>` | `nil` |
| Errors | values: `Result<T, E>` and `?`; `panic!` for unrecoverable bugs | exceptions with `raise` and `rescue` |
| Concurrency | OS threads with `Send`/`Sync` checked by the compiler; `async`/`await` needs an external runtime library | threads (limited for CPU-bound work in standard MRI by the global VM lock), fibers, and Ractors |
| Numbers | overflow panics in debug builds and wraps in release builds by default; explicit `checked_`, `wrapping_`, and `saturating_` methods | arbitrary-precision integers; `Float` is 64-bit |
| Strings | UTF-8 `String` and `&str`; indexing by byte range, not by character | mutable strings with an encoding, UTF-8 by default |
| Collections | `Vec`, `HashMap`, `HashSet`; iterator adapters | `Array`, `Hash`, `Set`, and `Enumerable` methods with blocks |
| Testing | built-in `#[test]` functions run by `cargo test` | RSpec or Minitest |
| Build and packages | Cargo and crates.io | Bundler and RubyGems |
| Naming | `snake_case` functions, `CamelCase` types | `snake_case` methods, `PascalCase` classes |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   system, convert incrementally: keep both running, convert one module at a
   time behind a stable boundary (a library interface, a process boundary, or a
   network API), and retire the Rust code last.
2. **Inventory the source.** List modules, public interfaces, dependencies,
   global state, I/O, configuration, and platform-specific behavior. Mark dead
   code and do not convert it.
3. **Pin behavior with tests first.** Run the existing Rust tests and add
   characterization tests (recorded inputs and outputs) for anything
   untested. These tests are the definition of "done". See [[unit-testing]].
4. **Map dependencies.** For each Rust library, choose a Ruby standard
   library feature, a maintained Ruby library, or a thin wrapper. Check
   licenses and maintenance status; do not assume an equivalent exists.
5. **Map types and data.** Define the Ruby types for the main data
   structures first, including serialization formats, so that stored data and
   network messages stay compatible.
6. **Convert bottom-up.** Start with leaf modules that have few dependencies,
   then work toward the entry points. Convert tests alongside the code, in the
   target's testing style (RSpec or Minitest).
7. **Re-express idioms.** Replace Rust patterns with the Ruby ones: source
   collections (`Vec`, `HashMap`, `HashSet`; iterator adapters) become target collections (`Array`, `Hash`, `Set`, and `Enumerable` methods with blocks), and naming
   follows Ruby convention (`snake_case` methods, `PascalCase` classes). Do not carry over workarounds for
   Rust limitations that Ruby does not have.
8. **Check the difference hazards** (next section) and handle each one
   deliberately.
9. **Verify by comparison.** Run the same inputs through both versions and
   diff the outputs, including error cases, edge cases, and large inputs. Then
   compare performance, memory use, startup time, and resource limits.
10. **Document and clean up.** Record intentional behavior changes, remove
    scaffolding and adapters, and update build, CI, and onboarding notes. See
    [[code-review-checklist]].

## Difference hazards

- **Memory.** The source uses compile-time ownership and borrowing. Remove explicit frees and destructors, but keep timely cleanup of files, sockets, locks, and handles: a garbage collector runs finalizers at unpredictable times, so use Ruby's resource-closing construct instead.
- **Types.** Rust is static and Ruby is dynamic. The compiler no longer enforces the contracts, so keep them as tests, documentation, and runtime checks at module boundaries.
- **Conditions.** Rust: conditions must be `bool`. Ruby: only `nil` and `false` are falsy (`0` and empty strings are truthy). Rewrite every condition explicitly so that zero, empty, and absent values keep their meaning.
- **Absence.** The source encodes absence in types (no null; absence is `Option<T>`). Ruby has `nil`, so decide where absent values may occur and document it; the compiler will not catch a missed case.
- **Errors.** The source returns errors as values (values: `Result<T, E>` and `?`; `panic!` for unrecoverable bugs); Ruby uses exceptions with `raise` and `rescue`. Convert to exceptions only at points where the caller can recover, and make sure no error value is silently ignored in the process.
- **Concurrency.** Rust: OS threads with `Send`/`Sync` checked by the compiler; `async`/`await` needs an external runtime library. Ruby: threads (limited for CPU-bound work in standard MRI by the global VM lock), fibers, and Ractors. Do not translate construct by construct; restate what must run in parallel, what must be ordered, and what state is shared, then express it with the target's model.
- **Numbers.** Rust: overflow panics in debug builds and wraps in release builds by default; explicit `checked_`, `wrapping_`, and `saturating_` methods. Ruby: arbitrary-precision integers; `Float` is 64-bit. Check integer widths, overflow, division, rounding, and floating-point formatting, especially in hashing, money, and time code.
- **Strings.** Rust: UTF-8 `String` and `&str`; indexing by byte range, not by character. Ruby: mutable strings with an encoding, UTF-8 by default. Length, indexing, slicing, and comparison can give different results for non-ASCII text, so test with accents, emoji, and mixed scripts.
- **Ordering.** Rust: `HashMap` order is unspecified and can vary between runs. Ruby: `Hash` keeps insertion order. Do not rely on iteration order unless the target guarantees it; sort explicitly where output order matters.

## Output format

Choose the shape that fits the request:

- **Converted code**: the Ruby code in fenced blocks, with a short list of
  every place where behavior or structure intentionally differs.
- **Migration plan**: scope, strategy, ordered module list, dependency
  mapping table, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — Rust to Ruby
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
  whether a Ruby feature or library exists, say so and point to the official
  documentation.
- **Keep data compatible**: file formats, database schemas, and wire
  protocols must not change by accident.
- **Flag what cannot be verified** (platform behavior, performance, undefined
  behavior in the source) instead of guessing.

## Self-check before answering

- Are the versions of Rust and Ruby stated or assumed?
- Does every hazard in the list above have a decision?
- Is each dependency mapped to a real, checked Ruby equivalent or flagged?
- Do tests exist for the converted behavior, and do they pass in the target?
- Is the output idiomatic Ruby, with Rust patterns removed?
- Are intentional behavior differences listed?

## Common pitfalls

- **Transliterating syntax** and keeping Rust structure and naming.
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

> Convert this Rust module into Ruby. It parses a CSV file, validates each
> row, and writes the valid rows to a database. Keep the same behavior for
> malformed rows and empty fields, tell me which libraries to use in Ruby,
> and list every place where the two languages behave differently.

## Learn more

- Rust: [https://www.rust-lang.org/](https://www.rust-lang.org/) for the official documentation.
- Ruby: [https://www.ruby-lang.org/](https://www.ruby-lang.org/) for the official documentation.
- [[rust-programming]] for Rust.
- [[ruby-programming]] for Ruby.
- [[programming-from-ruby-into-rust]] for the reverse direction.
- [[refactoring]] for restructuring within one language.
- [[unit-testing]] and [[test-driven-development]] for tests.
- [[code-review-checklist]] for reviewing the result.
