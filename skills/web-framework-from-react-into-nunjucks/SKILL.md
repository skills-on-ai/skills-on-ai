---
name: web-framework-from-react-into-nunjucks
description: Use when asked to convert, port, migrate, or rewrite a web UI from React into Nunjucks, including components, templates, state, effects, props and events, forms, styling, routing, rendering mode, and tests, while keeping behavior and accessibility the same. Distinct from [[react-programming]] and [[nunjucks-programming]] (writing in the framework itself), [[web-framework-from-nunjucks-into-react]] (the reverse direction), [[refactoring]] (restructuring code within one framework), and [[programming-from-javascript-into-typescript]] (converting a language, not a framework).
---

# Web Framework from React into Nunjucks

Convert a web UI written in React into Nunjucks. The goal is **the same
behavior, accessibility, and look in idiomatic Nunjucks**, not a line-by-line
transliteration. Frameworks differ most in how they track change, so a
literal translation of syntax usually runs but behaves differently, or fights
the target's model. The facts below summarize each framework's usual
approach; confirm details against the versions in use (React: https://react.dev/,
Nunjucks: https://mozilla.github.io/nunjucks/).

## Input required

- **The source code**: components, routes, shared state, and styles, with the
  React version.
- **The target**: Nunjucks version, language (JavaScript or TypeScript), and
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
   React and Nunjucks versions apply?
2. Must both frameworks run side by side during the migration?
3. Is the application rendered on the server, statically generated, or
   client-only?
4. Which tests, designs, or screenshots define correct behavior?
5. Which libraries (UI kit, state, forms, routing) need replacements?

## How the two frameworks differ

| Concept | React | Nunjucks |
|---|---|---|
| Kind | UI library; frameworks such as Next.js add routing and server rendering | JavaScript template engine inspired by Jinja2; not a UI framework |
| Source files | `.jsx` or `.tsx` function components | template files (often `.njk`) with `{% %}` tags and `{{ }}` output |
| Templates | JSX: JavaScript expressions, `&&` or ternaries for conditions, and `.map()` for lists | `{% if %}`, `{% for %}`, `{% extends %}`, `{% block %}`, `{% include %}`, macros, and filters, with autoescaping on by default |
| Reactivity | re-runs the component function when state changes and diffs a virtual DOM; hooks must follow the rules of hooks | none: output is rendered to a string once, on the server or at build time, with no client-side updates |
| State | `useState`, `useReducer`, context, or an external store such as Redux or Zustand | a context object passed to `render`, plus `{% set %}` variables |
| Derived values | computed during render, with `useMemo` for expensive values | filters and values computed before rendering |
| Effects and lifecycle | `useEffect` with a dependency array and a cleanup function | none; behavior lives in separate client JavaScript |
| Props | function parameters (a props object) | variables in the render context; macros take arguments |
| Events | camelCase handler props such as `onClick`; callbacks passed as props | none in the template; attach handlers with client JavaScript |
| Children | the `children` prop and render props | blocks, `{% include %}`, and `{% call %}` with macros |
| Forms | controlled inputs: a `value` plus an `onChange` handler | none |
| Shared state | Context, or an external store | global variables and template inheritance |
| Styling | CSS modules, CSS-in-JS, or utility classes; no built-in scoping | plain CSS linked from the layout |
| Routing and rendering | React Router, or a framework such as Next.js | handled by the host (an Express server or a static site generator such as Eleventy) |
| Testing | Jest or Vitest with React Testing Library | render templates with fixed contexts and compare the HTML |
| Build | Vite, or the toolchain of a framework such as Next.js | used inside a static site generator or called from a Node server |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   application, migrate incrementally: mount Nunjucks components inside
   React pages (or the reverse), convert route by route or leaf component by
   leaf component, and retire React last.
2. **Inventory the source.** List components with their props, events, and
   slots or children; shared state; routes and data loading; global styles;
   and third-party libraries.
3. **Pin behavior first.** Run existing tests, and add component, end-to-end,
   or screenshot tests for anything untested. These define "done".
   See [[unit-testing]].
4. **Map dependencies.** For each React library, choose a Nunjucks
   equivalent, a framework-neutral library, or a thin wrapper. Do not assume
   an equivalent exists; check maintenance and licensing.
5. **Map state and data flow.** Draw which component owns each piece of
   state, what is derived, and what is shared. Decide the Nunjucks home for each
   (a context object passed to `render`, plus `{% set %}` variables).
6. **Convert leaf components first.** Convert presentation components, then
   containers, then pages and routing. Keep each component's props, events,
   and markup contract stable.
7. **Re-express idioms.** Use Nunjucks's own constructs for effects, form
   bindings, and shared state; do not simulate React patterns inside
   Nunjucks.
8. **Check the difference hazards** (next section) and decide each one.
9. **Verify.** Compare behavior, keyboard and screen-reader use, rendered
   HTML, network calls, and visual output side by side. Measure bundle size,
   load time, and rendering performance.
10. **Clean up.** Remove adapters and the old framework from the build,
    update documentation and CI, and record intentional differences. See
    [[code-review-checklist]].

## Difference hazards

- **Reactivity.** React: re-runs the component function when state changes and diffs a virtual DOM; hooks must follow the rules of hooks. Nunjucks: none: output is rendered to a string once, on the server or at build time, with no client-side updates. Do not translate hook for hook or directive for directive; restate what depends on what, then use the target's update model. Remove memoization workarounds (`useMemo`, `useCallback`, `memo`) that only existed to limit re-renders, unless the target needs equivalents.
- **Templates.** React: JSX: JavaScript expressions, `&&` or ternaries for conditions, and `.map()` for lists. Nunjucks: `{% if %}`, `{% for %}`, `{% extends %}`, `{% block %}`, `{% include %}`, macros, and filters, with autoescaping on by default. Convert conditions, loops, and keys deliberately; keyed lists in particular must keep stable identity, or focus, scroll position, and input state will reset.
- **State.** React: `useState`, `useReducer`, context, or an external store such as Redux or Zustand. Nunjucks: a context object passed to `render`, plus `{% set %}` variables. Derived values: computed during render, with `useMemo` for expensive values becomes filters and values computed before rendering. Keep one source of truth, and avoid copying derived data into separate state.
- **Effects and lifecycle.** React: `useEffect` with a dependency array and a cleanup function. Nunjucks: none; behavior lives in separate client JavaScript. Check cleanup of timers, listeners, and subscriptions, and what runs on the server compared with the client.
- **Props, events, and children.** Props: function parameters (a props object) become variables in the render context; macros take arguments. Events: camelCase handler props such as `onClick`; callbacks passed as props become none in the template; attach handlers with client JavaScript. Children: the `children` prop and render props become blocks, `{% include %}`, and `{% call %}` with macros. Keep each component's public contract the same.
- **Forms and two-way binding.** React: controlled inputs: a `value` plus an `onChange` handler. Nunjucks: none. Check validation, focus handling, IME input, and when a field's value commits.
- **Sharing state.** React: Context, or an external store. Nunjucks: global variables and template inheritance. Map the scope and lifetime of each shared value, not only its API.
- **Styling.** React: CSS modules, CSS-in-JS, or utility classes; no built-in scoping. Nunjucks: plain CSS linked from the layout. Check selector specificity, scoping, and global styles after the move, and compare screenshots.
- **Routing and rendering.** React: React Router, or a framework such as Next.js. Nunjucks: handled by the host (an Express server or a static site generator such as Eleventy). Decide server rendering, static generation, or client rendering explicitly, and check hydration, data loading, and SEO-relevant markup.
- **No client behavior in the target.** Nunjucks renders HTML once, with no client-side state. Interactive parts must stay in separate client JavaScript, or move to a client framework; decide that before converting.
- **Accessibility.** Re-test keyboard navigation, focus order, labels, and live regions; conversions often drop attributes silently. See [[web-content-accessibility-guidelines]].

## Output format

Choose the shape that fits the request:

- **Converted component**: the Nunjucks code in fenced blocks, with a short
  list of intentional differences.
- **Migration plan**: scope, strategy, component order, dependency mapping,
  state map, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — React to Nunjucks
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
  a Nunjucks feature exists, say so and point to the official documentation.
- **Keep URLs, markup contracts, and data formats stable** unless a change is
  agreed.
- **Flag what cannot be verified**, such as performance or server behavior,
  instead of guessing.

## Self-check before answering

- Are the React and Nunjucks versions stated or assumed?
- Does every hazard above have a decision?
- Is each library mapped to a real, checked Nunjucks option or flagged?
- Is state ownership explicit, with no duplicated derived state?
- Do accessibility, routing, and rendering mode match the source?
- Are intentional differences listed?

## Common pitfalls

- **Transliterating syntax** while keeping React's mental model.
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

> Convert this React component into Nunjucks. It shows a searchable list of
> items, lets the user delete an item, and loads the data from an API. Keep
> the same props and events, tell me which libraries to use in Nunjucks, and
> list every place where the two frameworks behave differently.

## Learn more

- React: [https://react.dev/](https://react.dev/) for the official documentation.
- Nunjucks: [https://mozilla.github.io/nunjucks/](https://mozilla.github.io/nunjucks/) for the official documentation.
- [[react-programming]] for React.
- [[nunjucks-programming]] for Nunjucks.
- [[web-framework-from-nunjucks-into-react]] for the reverse direction.
- [[refactoring]] for restructuring within one framework.
- [[unit-testing]] for tests, and [[web-content-accessibility-guidelines]]
  for accessibility.
- [[code-review-checklist]] for reviewing the result.
