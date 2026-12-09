---
name: web-framework-from-svelte-into-alpine
description: Use when asked to convert, port, migrate, or rewrite a web UI from Svelte into Alpine, including components, templates, state, effects, props and events, forms, styling, routing, rendering mode, and tests, while keeping behavior and accessibility the same. Distinct from [[svelte-programming]] and [[alpine-programming]] (writing in the framework itself), [[web-framework-from-alpine-into-svelte]] (the reverse direction), [[refactoring]] (restructuring code within one framework), and [[programming-from-javascript-into-typescript]] (converting a language, not a framework).
---

# Web Framework from Svelte into Alpine

Convert a web UI written in Svelte into Alpine. The goal is **the same
behavior, accessibility, and look in idiomatic Alpine**, not a line-by-line
transliteration. Frameworks differ most in how they track change, so a
literal translation of syntax usually runs but behaves differently, or fights
the target's model. The facts below summarize each framework's usual
approach; confirm details against the versions in use (Svelte: https://svelte.dev/,
Alpine: https://alpinejs.dev/).

## Input required

- **The source code**: components, routes, shared state, and styles, with the
  Svelte version.
- **The target**: Alpine version, language (JavaScript or TypeScript), and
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
   Svelte and Alpine versions apply?
2. Must both frameworks run side by side during the migration?
3. Is the application rendered on the server, statically generated, or
   client-only?
4. Which tests, designs, or screenshots define correct behavior?
5. Which libraries (UI kit, state, forms, routing) need replacements?

## How the two frameworks differ

| Concept | Svelte | Alpine |
|---|---|---|
| Kind | compiler-based UI framework; SvelteKit is the full-stack meta-framework | lightweight library that adds behavior to server-rendered HTML through attributes |
| Source files | `.svelte` single-file components (script, markup, style) | plain HTML with `x-` attributes; no component files and no build step required |
| Templates | HTML-like markup with `{expression}`, `{#if}`, `{#each}`, and `{#await}` blocks | directives such as `x-data`, `x-show`, `x-if` and `x-for` (on `<template>` elements), `x-bind` (`:`), `x-on` (`@`), `x-text`, and `x-model` |
| Reactivity | compile-time reactivity with no virtual DOM; in Svelte 5, runes such as `$state`, `$derived`, and `$effect` | proxy-based reactive data declared in `x-data`, updating the DOM directly |
| State | `$state` in components or `.svelte.js` modules, or stores (`writable`) | `x-data` objects, `Alpine.data` for reusable components, and `Alpine.store` for global state |
| Derived values | `$derived` | JavaScript getters in `x-data`, or inline expressions |
| Effects and lifecycle | `$effect` and `onMount` | `x-effect`, `x-init`, and `$watch` |
| Props | `$props()` in Svelte 5 (`export let` in Svelte 4) | no formal props; pass values through `x-data` arguments or data attributes |
| Events | event attributes such as `onclick` in Svelte 5 (`on:click` in Svelte 4); callback props for custom events | `x-on` (`@event`), and `$dispatch` for custom events |
| Children | snippets and `{@render}` in Svelte 5 (slots in Svelte 4) | no slot system; reuse markup with server-side includes |
| Forms | `bind:value` and related bindings | `x-model` |
| Shared state | context (`setContext`, `getContext`), stores, or shared `$state` modules | `Alpine.store`, and nested `x-data` scopes inherit from their ancestors |
| Styling | scoped `<style>` blocks by default | plain CSS, with `x-transition` for transitions |
| Routing and rendering | SvelteKit file-based routing, with load functions and server-side rendering | none; the server handles routing |
| Testing | Vitest with Testing Library; Playwright for end-to-end tests | browser-level tests (for example Playwright), since behavior lives in the HTML |
| Build | Vite with the Svelte plugin | a script tag or an npm package; no compiler required |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   application, migrate incrementally: mount Alpine components inside
   Svelte pages (or the reverse), convert route by route or leaf component by
   leaf component, and retire Svelte last.
2. **Inventory the source.** List components with their props, events, and
   slots or children; shared state; routes and data loading; global styles;
   and third-party libraries.
3. **Pin behavior first.** Run existing tests, and add component, end-to-end,
   or screenshot tests for anything untested. These define "done".
   See [[unit-testing]].
4. **Map dependencies.** For each Svelte library, choose a Alpine
   equivalent, a framework-neutral library, or a thin wrapper. Do not assume
   an equivalent exists; check maintenance and licensing.
5. **Map state and data flow.** Draw which component owns each piece of
   state, what is derived, and what is shared. Decide the Alpine home for each
   (`x-data` objects, `Alpine.data` for reusable components, and `Alpine.store` for global state).
6. **Convert leaf components first.** Convert presentation components, then
   containers, then pages and routing. Keep each component's props, events,
   and markup contract stable.
7. **Re-express idioms.** Use Alpine's own constructs for effects, form
   bindings, and shared state; do not simulate Svelte patterns inside
   Alpine.
8. **Check the difference hazards** (next section) and decide each one.
9. **Verify.** Compare behavior, keyboard and screen-reader use, rendered
   HTML, network calls, and visual output side by side. Measure bundle size,
   load time, and rendering performance.
10. **Clean up.** Remove adapters and the old framework from the build,
    update documentation and CI, and record intentional differences. See
    [[code-review-checklist]].

## Difference hazards

- **Reactivity.** Svelte: compile-time reactivity with no virtual DOM; in Svelte 5, runes such as `$state`, `$derived`, and `$effect`. Alpine: proxy-based reactive data declared in `x-data`, updating the DOM directly. Do not translate hook for hook or directive for directive; restate what depends on what, then use the target's update model.
- **Templates.** Svelte: HTML-like markup with `{expression}`, `{#if}`, `{#each}`, and `{#await}` blocks. Alpine: directives such as `x-data`, `x-show`, `x-if` and `x-for` (on `<template>` elements), `x-bind` (`:`), `x-on` (`@`), `x-text`, and `x-model`. Convert conditions, loops, and keys deliberately; keyed lists in particular must keep stable identity, or focus, scroll position, and input state will reset.
- **State.** Svelte: `$state` in components or `.svelte.js` modules, or stores (`writable`). Alpine: `x-data` objects, `Alpine.data` for reusable components, and `Alpine.store` for global state. Derived values: `$derived` becomes JavaScript getters in `x-data`, or inline expressions. Keep one source of truth, and avoid copying derived data into separate state.
- **Effects and lifecycle.** Svelte: `$effect` and `onMount`. Alpine: `x-effect`, `x-init`, and `$watch`. Check cleanup of timers, listeners, and subscriptions, and what runs on the server compared with the client.
- **Props, events, and children.** Props: `$props()` in Svelte 5 (`export let` in Svelte 4) become no formal props; pass values through `x-data` arguments or data attributes. Events: event attributes such as `onclick` in Svelte 5 (`on:click` in Svelte 4); callback props for custom events become `x-on` (`@event`), and `$dispatch` for custom events. Children: snippets and `{@render}` in Svelte 5 (slots in Svelte 4) become no slot system; reuse markup with server-side includes. Keep each component's public contract the same.
- **Forms and two-way binding.** Svelte: `bind:value` and related bindings. Alpine: `x-model`. Check validation, focus handling, IME input, and when a field's value commits.
- **Sharing state.** Svelte: context (`setContext`, `getContext`), stores, or shared `$state` modules. Alpine: `Alpine.store`, and nested `x-data` scopes inherit from their ancestors. Map the scope and lifetime of each shared value, not only its API.
- **Styling.** Svelte: scoped `<style>` blocks by default. Alpine: plain CSS, with `x-transition` for transitions. Check selector specificity, scoping, and global styles after the move, and compare screenshots.
- **Routing and rendering.** Svelte: SvelteKit file-based routing, with load functions and server-side rendering. Alpine: none; the server handles routing. Decide server rendering, static generation, or client rendering explicitly, and check hydration, data loading, and SEO-relevant markup.
- **Progressive enhancement, not components.** Alpine adds behavior to server-rendered HTML, so component trees, typed props, and slots have no direct equivalent. Keep markup on the server and reduce client state to what each region needs.
- **Accessibility.** Re-test keyboard navigation, focus order, labels, and live regions; conversions often drop attributes silently. See [[web-content-accessibility-guidelines]].

## Output format

Choose the shape that fits the request:

- **Converted component**: the Alpine code in fenced blocks, with a short
  list of intentional differences.
- **Migration plan**: scope, strategy, component order, dependency mapping,
  state map, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — Svelte to Alpine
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
  a Alpine feature exists, say so and point to the official documentation.
- **Keep URLs, markup contracts, and data formats stable** unless a change is
  agreed.
- **Flag what cannot be verified**, such as performance or server behavior,
  instead of guessing.

## Self-check before answering

- Are the Svelte and Alpine versions stated or assumed?
- Does every hazard above have a decision?
- Is each library mapped to a real, checked Alpine option or flagged?
- Is state ownership explicit, with no duplicated derived state?
- Do accessibility, routing, and rendering mode match the source?
- Are intentional differences listed?

## Common pitfalls

- **Transliterating syntax** while keeping Svelte's mental model.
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

> Convert this Svelte component into Alpine. It shows a searchable list of
> items, lets the user delete an item, and loads the data from an API. Keep
> the same props and events, tell me which libraries to use in Alpine, and
> list every place where the two frameworks behave differently.

## Learn more

- Svelte: [https://svelte.dev/](https://svelte.dev/) for the official documentation.
- Alpine: [https://alpinejs.dev/](https://alpinejs.dev/) for the official documentation.
- [[svelte-programming]] for Svelte.
- [[alpine-programming]] for Alpine.
- [[web-framework-from-alpine-into-svelte]] for the reverse direction.
- [[refactoring]] for restructuring within one framework.
- [[unit-testing]] for tests, and [[web-content-accessibility-guidelines]]
  for accessibility.
- [[code-review-checklist]] for reviewing the result.
