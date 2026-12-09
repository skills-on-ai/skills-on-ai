---
name: ruby-programming
description: Use when asked to write, explain, or debug general-purpose Ruby code — blocks, Enumerable, symbols, modules and mixins, Struct and Data, exceptions, truthiness — independent of any framework such as Rails. Distinct from [[python-programming]] (a similar dynamic language with different idioms) and [[programming-from-python-into-ruby]] (converting code between languages).
---

# Ruby Programming

Covers the Ruby language: dynamically typed, object-oriented, where every
value is an object and methods are called by sending messages. This skill
covers the language and standard library, not a framework such as Rails.

## Blocks and Enumerable

```ruby
squares = [1, 2, 3].map { |n| n * n }        # => [1, 4, 9]
evens   = (1..10).select(&:even?)            # => [2, 4, 6, 8, 10]

def twice
  yield
  yield
end

twice { puts "hi" }
```

A block is a chunk of code passed to a method, which runs it with `yield`.
`Enumerable` supplies `map`, `select`, `reduce`, and many more to any class
that defines `each`. Use `{ }` for one-line blocks and `do ... end` for
multi-line ones.

## Truthiness

Only `nil` and `false` are falsy. `0`, empty strings, and empty arrays are
truthy. This differs from Python and JavaScript, so check conditions when
porting.

## Classes, modules, and mixins

```ruby
module Greeter
  def greet
    "Hello, #{name}"
  end
end

class Person
  include Greeter
  attr_reader :name

  def initialize(name)
    @name = name
  end
end

Person.new("Ada").greet   # => "Hello, Ada"
```

A class has single inheritance but can `include` any number of modules to
share behavior. `attr_reader`, `attr_writer`, and `attr_accessor` generate
accessors. Instance variables start with `@`.

## Symbols, hashes, and data

```ruby
user = { name: "Ada", role: :admin }
user[:name]                      # => "Ada"

Point = Struct.new(:x, :y)
Coord = Data.define(:lat, :lon)  # immutable; Ruby 3.2 and later
```

Symbols are immutable, interned names, commonly used as hash keys. `Hash`
keeps insertion order. `Struct` makes small mutable value classes; `Data` makes
immutable ones.

## Errors

```ruby
begin
  Integer("abc")
rescue ArgumentError => e
  puts "bad input: #{e.message}"
ensure
  puts "done"
end
```

Raise with `raise`, handle with `rescue`, and always clean up in `ensure`.
Rescue specific classes, not bare `Exception`. Use the safe-navigation
operator `&.` to call a method only when the receiver is not `nil`.

## Strings and mutability

Strings are mutable. Add `# frozen_string_literal: true` at the top of a
file to make string literals immutable, which avoids accidental mutation
and extra allocations. Methods ending in `!` (such as `upcase!`) usually
mutate the receiver; methods ending in `?` return a boolean.

## Tooling

Bundler manages gems from a `Gemfile`; RubyGems is the package registry;
Minitest and RSpec are the common test frameworks; RuboCop is the common
linter.

## Common pitfalls

- **Assuming `0` or `""` is falsy** — both are truthy.
- **Mutating a string or array that other code shares** — copy with `dup`
  or freeze it.
- **A mutable default argument or constant** shared across calls.
- **Rescuing `Exception`** — it also catches signals and system exits; rescue
  `StandardError` or something narrower.
- **Monkey patching** core classes globally — prefer refinements or
  subclasses.
- **Relying on implicit return** in long methods — the last expression is
  the return value, so a stray statement changes the result.
- **Misreading `nil`** — calling a method on `nil` raises `NoMethodError`.
- **Confusing blocks, procs, and lambdas** — `return` behaves differently in
  each.

## Learn more

- [Ruby documentation](https://www.ruby-lang.org/en/documentation/)
- [Ruby core and standard library reference](https://docs.ruby-lang.org/)
- [[python-programming]] for a similar dynamic language.
- [[programming-from-python-into-ruby]] and
  [[programming-from-ruby-into-python]] for converting code.
