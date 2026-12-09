---
name: elixir-programming
description: Use when asked to write, explain, or debug general-purpose Elixir code — pattern matching, the pipe operator, tagged-tuple error handling, processes, GenServer, supervision — independent of any framework such as Phoenix. Distinct from [[python-programming]] and [[rust-programming]] (other general-purpose languages) and [[programming-from-python-into-elixir]] (converting code between languages).
---

# Elixir Programming

Covers the Elixir language: functional, dynamically typed, with immutable
data, running on the Erlang VM (BEAM), which is built for many lightweight
concurrent processes and fault tolerance. This skill covers the language and
its standard library (OTP basics), not a framework such as Phoenix.

## Pattern matching and functions

```elixir
defmodule Shape do
  def area({:circle, r}), do: :math.pi() * r * r
  def area({:square, side}), do: side * side
end

{:ok, value} = {:ok, 42}   # = is a match, not just assignment
```

`=` is the match operator. Function clauses are tried in order, and the
first whose pattern matches runs. Add guards with `when`. A function that
matches no clause raises `FunctionClauseError`.

## Pipes and Enum

```elixir
"  hello world "
|> String.trim()
|> String.split(" ")
|> Enum.map(&String.capitalize/1)
|> Enum.join(" ")
```

The pipe operator `|>` passes the result of the left side as the first
argument of the right side. `Enum` works eagerly on whole collections;
`Stream` is lazy.

## Immutability

Data never changes in place. `Map.put(map, :a, 1)` returns a new map, so
rebinding a variable is not mutation: other holders of the old value are
unaffected. Lists are linked lists, so appending to the end is slow;
prepend with `[head | tail]` instead.

## Errors: tuples first, exceptions rarely

```elixir
with {:ok, user} <- fetch_user(id),
     {:ok, account} <- fetch_account(user) do
  {:ok, account.balance}
else
  {:error, reason} -> {:error, reason}
end
```

By convention, functions return `{:ok, value}` or `{:error, reason}`, and
`with` chains the happy path. Functions ending in `!` raise instead.
Reserve exceptions for unexpected failures; the "let it crash" approach
lets a supervisor restart the failing process.

## Processes, GenServer, and supervision

```elixir
defmodule Counter do
  use GenServer

  def start_link(n), do: GenServer.start_link(__MODULE__, n)
  def increment(pid), do: GenServer.cast(pid, :increment)
  def value(pid), do: GenServer.call(pid, :value)

  @impl true
  def init(n), do: {:ok, n}

  @impl true
  def handle_cast(:increment, n), do: {:noreply, n + 1}

  @impl true
  def handle_call(:value, _from, n), do: {:reply, n, n}
end
```

Processes are isolated, lightweight, and communicate only by messages. A
`GenServer` is a process that owns state and handles calls (synchronous) and
casts (asynchronous). A `Supervisor` starts child processes and restarts
them under a chosen strategy. Shared mutable state is replaced by a process
that owns the state.

## Tooling

`mix` creates projects and runs tasks and tests; Hex is the package
registry; `ExUnit` is the built-in test framework (run with `mix test`).

## Common pitfalls

- **Treating `=` as assignment only** — it raises `MatchError` when the
  pattern does not match.
- **Appending to lists in a loop** — use prepend then `Enum.reverse/1`, or a
  different structure.
- **Long-running work inside a GenServer callback** — it blocks every other
  caller of that process.
- **Using exceptions for expected failures** instead of tagged tuples.
- **Unsupervised processes** — a crash goes unnoticed and is not restarted.
- **Assuming map key order** — do not depend on it.
- **Atoms created from user input** — atoms are never garbage collected.
- **Expecting object-style state** — there are no objects; model state in
  processes or pass it explicitly.

## Learn more

- [Elixir documentation](https://hexdocs.pm/elixir/)
- [Elixir website](https://elixir-lang.org/) — guides and getting started.
- [[python-programming]] and [[rust-programming]] for contrast with other
  languages.
- [[programming-from-python-into-elixir]] and
  [[programming-from-elixir-into-python]] for converting code.
