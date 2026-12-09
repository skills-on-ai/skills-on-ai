---
name: solid-programming
description: Use when asked to write, explain, or debug general-purpose Solid (SolidJS) code — signals, memos, effects, stores, control-flow components, props handling — as a JavaScript/TypeScript UI framework with fine-grained reactivity and no virtual DOM. Distinct from [[react-programming]] (similar JSX, but components re-render), [[svelte-programming]] (compile-time reactivity with its own file format), and [[web-framework-from-react-into-solid]] (converting an application between frameworks).
---

# Solid Programming

Covers Solid itself (SolidJS): a UI library built on [[javascript-programming]]
or [[typescript-programming]] that uses JSX like React but updates the DOM
directly through **fine-grained reactivity**, with no virtual DOM. Component
functions run **once**; only the expressions that read a signal re-run when it
changes. SolidStart is the meta-framework for routing and server rendering.
This skill covers the library, not SolidStart. Confirm the version in use,
since details change between releases.

## Signals

```tsx
import { createSignal } from "solid-js";

function Counter() {
  const [count, setCount] = createSignal(0);
  return (
    <button onClick={() => setCount(count() + 1)}>
      Clicked {count()} times
    </button>
  );
}
```

`createSignal` returns a getter and a setter. **The getter is a function:**
write `count()`, not `count`. Reading a signal inside JSX, a memo, or an
effect subscribes that spot to it.

## Derived values and effects

```tsx
import { createSignal, createMemo, createEffect, onCleanup } from "solid-js";

const [count, setCount] = createSignal(0);
const doubled = createMemo(() => count() * 2);

createEffect(() => {
  console.log("count is", count());
});

const id = setInterval(() => setCount(c => c + 1), 1000);
onCleanup(() => clearInterval(id));
```

`createMemo` caches a derived value; a plain function that reads signals also
works for cheap derivations. `createEffect` re-runs when the signals it reads
change, with **no dependency array**: dependencies are tracked automatically.
`onCleanup` runs when the owning scope is disposed or re-run.

## Control flow components

```tsx
import { Show, For } from "solid-js";

<Show when={user()} fallback={<p>Loading</p>}>
  {u => <p>{u().name}</p>}
</Show>

<For each={items()}>
  {item => <li>{item.label}</li>}
</For>
```

Use `<Show>`, `<For>`, `<Switch>`/`<Match>`, and `<Index>` instead of `&&`,
ternaries, and `.map()` in JSX when the list or condition changes, so Solid
updates only the parts that changed rather than recreating them.

## Props

```tsx
function Greeting(props: { name: string }) {
  return <p>Hello, {props.name}</p>;      // reads stay reactive
}
```

Props are reactive getters on the props object. **Do not destructure props**
(`const { name } = props`) in the component body, because that reads the value
once and loses reactivity. Use `props.name` directly, or `splitProps` and
`mergeProps` for rest and default handling.

## Stores

```tsx
import { createStore } from "solid-js/store";

const [state, setState] = createStore({ todos: [] as string[] });
setState("todos", todos => [...todos, "write docs"]);
```

`createStore` gives nested reactive objects whose individual properties are
tracked. Use it for structured state, and signals for single values.

## Context and async data

`createContext` and `useContext` share state down a component tree.
`createResource` loads asynchronous data and works with `<Suspense>` and
error boundaries (`<ErrorBoundary>`).

## Tooling

Vite with `vite-plugin-solid` is the usual build setup; Vitest with Solid
Testing Library for tests; Solid Router or SolidStart for routing.

## Common pitfalls

- **Destructuring props** — loses reactivity.
- **Forgetting to call the getter** — `count` is a function, `count()` is the
  value.
- **Reading signals outside a tracking scope** (for example once in the
  component body, then using the result) — the value never updates.
- **Expecting re-renders** — the component body runs once; put changing
  logic in effects, memos, or JSX expressions.
- **Using `.map()` for dynamic lists** — use `<For>` to keep DOM nodes stable.
- **Adding dependency arrays** like React's — they do not exist.
- **Mutating store objects directly** — use the setter so changes are
  tracked.
- **Missing `onCleanup`** for timers and listeners.

## Learn more

- [Solid documentation](https://docs.solidjs.com/)
- [Solid website](https://www.solidjs.com/)
- [[react-programming]] and [[svelte-programming]] for contrast.
- [[web-framework-from-react-into-solid]] and
  [[web-framework-from-solid-into-react]] for converting between frameworks.
