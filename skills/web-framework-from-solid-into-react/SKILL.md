---
name: web-framework-from-solid-into-react
description: Use when asked to convert, port, migrate, or rewrite a web UI from Solid into React, including components, templates, state, effects, props and events, forms, styling, routing, rendering mode, and tests, while keeping behavior and accessibility the same. Distinct from [[solid-programming]] and [[react-programming]] (writing in the framework itself), [[web-framework-from-react-into-solid]] (the reverse direction), [[refactoring]] (restructuring code within one framework), and [[programming-from-javascript-into-typescript]] (converting a language, not a framework).
---

# Web Framework from Solid into React

Convert a web UI written in Solid into React. The goal is **the same
behavior, accessibility, and look in idiomatic React**, not a line-by-line
transliteration. Frameworks differ most in how they track change, so a
literal translation of syntax usually runs but behaves differently, or fights
the target's model. The facts below summarize each framework's usual
approach; confirm details against the versions in use (Solid: https://www.solidjs.com/,
React: https://react.dev/).

## Pair-specific notes

Component functions now re-run on every state change. Replace signals with `useState` (reading a value, not calling a getter), `createEffect` with `useEffect` and an explicit dependency array, `<For>` and `<Show>` with `.map()` and conditionals, and add stable `key` props. Prop destructuring becomes safe.

## Input required

- **The source code**: components, routes, shared state, and styles, with the
  Solid version.
- **The target**: React version, language (JavaScript or TypeScript), and
  whether a meta-framework or build tool is already chosen.
- **Scope**: one component, one page, or the whole application; one-time
  rewrite or gradual migration.
- **Behavior to preserve**: tests, designs, accessibility requirements,
  performance budgets, and URLs.
- **Dependencies**: UI libraries, state libraries, form libraries, and
  server integration.

If details are missing, state assumptions or ask the questions below once,
then proceed.

## Questions to ask first

Ask in **one batch of at most five questions**, skipping any already answered:

1. What is being converted (one component or the whole app), and which
   Solid and React versions apply?
2. Must both frameworks run side by side during the migration?
3. Is the application rendered on the server, statically generated, or
   client-only?
4. Which tests, designs, or screenshots define correct behavior?
5. Which libraries (UI kit, state, forms, routing) need replacements?

## How the two frameworks differ

| Concept | Solid | React |
|---|---|---|
| Kind | UI library with fine-grained reactivity and no virtual DOM; SolidStart is the meta-framework | UI library; frameworks such as Next.js add routing and server rendering |
| Source files | `.jsx` or `.tsx` components | `.jsx` or `.tsx` function components |
| Templates | JSX compiled to direct DOM updates, with control flow through `<Show>`, `<For>`, and `<Switch>` components | JSX: JavaScript expressions, `&&` or ternaries for conditions, and `.map()` for lists |
| Reactivity | signals: component functions run once, and only the expressions that read a signal re-run | re-runs the component function when state changes and diffs a virtual DOM; hooks must follow the rules of hooks |
| State | `createSignal` and `createStore` | `useState`, `useReducer`, context, or an external store such as Redux or Zustand |
| Derived values | `createMemo`, or plain functions that read signals | computed during render, with `useMemo` for expensive values |
| Effects and lifecycle | `createEffect` (dependencies tracked automatically), `onMount`, and `onCleanup` | `useEffect` with a dependency array and a cleanup function |
| Props | a props object that must not be destructured, or reactivity is lost | function parameters (a props object) |
| Events | JSX handlers such as `onClick` | camelCase handler props such as `onClick`; callbacks passed as props |
| Children | `props.children` and the `children` helper | the `children` prop and render props |
| Forms | a value plus an input handler (no built-in two-way binding) | controlled inputs: a `value` plus an `onChange` handler |
| Shared state | context (`createContext`), or signals and stores in modules | Context, or an external store |
| Styling | CSS modules or any CSS approach; no built-in scoping | CSS modules, CSS-in-JS, or utility classes; no built-in scoping |
| Routing and rendering | Solid Router, or SolidStart | React Router, or a framework such as Next.js |
| Testing | Vitest with Solid Testing Library | Jest or Vitest with React Testing Library |
| Build | Vite with `vite-plugin-solid` | Vite, or the toolchain of a framework such as Next.js |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   application, migrate incrementally: mount React components inside
   Solid pages (or the reverse), convert route by route or leaf component by
   leaf component, and retire Solid last.
2. **Inventory the source.** List components with their props, events, and
   slots or children; shared state; routes and data loading; global styles;
   and third-party libraries.
3. **Pin behavior first.** Run existing tests, and add component, end-to-end,
   or screenshot tests for anything untested. These define "done".
   See [[unit-testing]].
4. **Map dependencies.** For each Solid library, choose a React
   equivalent, a framework-neutral library, or a thin wrapper. Do not assume
   an equivalent exists; check maintenance and licensing.
5. **Map state and data flow.** Draw which component owns each piece of
   state, what is derived, and what is shared. Decide the React home for each
   (`useState`, `useReducer`, context, or an external store such as Redux or Zustand).
6. **Convert leaf components first.** Convert presentation components, then
   containers, then pages and routing. Keep each component's props, events,
   and markup contract stable.
7. **Re-express idioms.** Use React's own constructs for effects, form
   bindings, and shared state; do not simulate Solid patterns inside
   React.
8. **Check the difference hazards** (next section) and decide each one.
9. **Verify.** Compare behavior, keyboard and screen-reader use, rendered
   HTML, network calls, and visual output side by side. Measure bundle size,
   load time, and rendering performance.
10. **Clean up.** Remove adapters and the old framework from the build,
    update documentation and CI, and record intentional differences. See
    [[code-review-checklist]].

## Difference hazards

- **Reactivity.** Solid: signals: component functions run once, and only the expressions that read a signal re-run. React: re-runs the component function when state changes and diffs a virtual DOM; hooks must follow the rules of hooks. Do not translate hook for hook or directive for directive; restate what depends on what, then use the target's update model. Watch for stale closures and missing dependencies in effects, and for state updates that should use the functional form.
- **Templates.** Solid: JSX compiled to direct DOM updates, with control flow through `<Show>`, `<For>`, and `<Switch>` components. React: JSX: JavaScript expressions, `&&` or ternaries for conditions, and `.map()` for lists. Convert conditions, loops, and keys deliberately; keyed lists in particular must keep stable identity, or focus, scroll position, and input state will reset.
- **State.** Solid: `createSignal` and `createStore`. React: `useState`, `useReducer`, context, or an external store such as Redux or Zustand. Derived values: `createMemo`, or plain functions that read signals becomes computed during render, with `useMemo` for expensive values. Keep one source of truth, and avoid copying derived data into separate state.
- **Effects and lifecycle.** Solid: `createEffect` (dependencies tracked automatically), `onMount`, and `onCleanup`. React: `useEffect` with a dependency array and a cleanup function. Check cleanup of timers, listeners, and subscriptions, and what runs on the server compared with the client.
- **Props, events, and children.** Props: a props object that must not be destructured, or reactivity is lost become function parameters (a props object). Events: JSX handlers such as `onClick` become camelCase handler props such as `onClick`; callbacks passed as props. Children: `props.children` and the `children` helper become the `children` prop and render props. Keep each component's public contract the same.
- **Forms and two-way binding.** Solid: a value plus an input handler (no built-in two-way binding). React: controlled inputs: a `value` plus an `onChange` handler. Check validation, focus handling, IME input, and when a field's value commits.
- **Sharing state.** Solid: context (`createContext`), or signals and stores in modules. React: Context, or an external store. Map the scope and lifetime of each shared value, not only its API.
- **Styling.** Solid: CSS modules or any CSS approach; no built-in scoping. React: CSS modules, CSS-in-JS, or utility classes; no built-in scoping. Check selector specificity, scoping, and global styles after the move, and compare screenshots.
- **Routing and rendering.** Solid: Solid Router, or SolidStart. React: React Router, or a framework such as Next.js. Decide server rendering, static generation, or client rendering explicitly, and check hydration, data loading, and SEO-relevant markup.
- **Accessibility.** Re-test keyboard navigation, focus order, labels, and live regions; conversions often drop attributes silently. See [[web-content-accessibility-guidelines]].

## Output format

Choose the shape that fits the request:

- **Converted component**: the React code in fenced blocks, with a short
  list of intentional differences.
- **Migration plan**: scope, strategy, component order, dependency mapping,
  state map, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — Solid to React
Scope: [components, routes]
Behavior preserved by: [tests, screenshots]
Dependency mapping: [source library -> target choice]
State map: [owner, derived values, shared state]
Intentional differences: [list]
Open questions and risks: [list]
```

## Ground rules

- **Behavior first, syntax second.** Match what users see and do, then make
  the code idiomatic.
- **Test before and after**, including keyboard and screen-reader behavior.
- **Convert in small steps** that build and pass at each step.
- **Do not invent** APIs, packages, or framework features; if unsure whether
  a React feature exists, say so and point to the official documentation.
- **Keep URLs, markup contracts, and data formats stable** unless a change is
  agreed.
- **Flag what cannot be verified**, such as performance or server behavior,
  instead of guessing.

## Self-check before answering

- Are the Solid and React versions stated or assumed?
- Does every hazard above have a decision?
- Is each library mapped to a real, checked React option or flagged?
- Is state ownership explicit, with no duplicated derived state?
- Do accessibility, routing, and rendering mode match the source?
- Are intentional differences listed?

## Common pitfalls

- **Transliterating syntax** while keeping Solid's mental model.
- **Converting without tests**, so regressions are invisible.
- **Big-bang rewrites** of a large application with no side-by-side period.
- **Duplicated state** that should be derived.
- **Lost cleanup** of timers, listeners, and subscriptions.
- **Unstable list keys**, which reset focus and input state.
- **Dropped accessibility attributes** and focus management.
- **Style leakage** after moving from scoped to global styles, or the reverse.
- **Mismatched rendering mode**, causing hydration errors or missing SEO
  markup.
- **Assuming a library has an equivalent** with the same behavior.

## Example prompt

> Convert this Solid component into React. It shows a searchable list of
> items, lets the user delete an item, and loads the data from an API. Keep
> the same props and events, tell me which libraries to use in React, and
> list every place where the two frameworks behave differently.

## Learn more

- Solid: [https://www.solidjs.com/](https://www.solidjs.com/) for the official documentation.
- React: [https://react.dev/](https://react.dev/) for the official documentation.
- [[solid-programming]] for Solid.
- [[react-programming]] for React.
- [[web-framework-from-react-into-solid]] for the reverse direction.
- [[refactoring]] for restructuring within one framework.
- [[unit-testing]] for tests, and [[web-content-accessibility-guidelines]]
  for accessibility.
- [[code-review-checklist]] for reviewing the result.
