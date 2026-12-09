---
name: web-framework-from-nunjucks-into-alpine
description: Use when asked to convert, port, migrate, or rewrite a web UI from Nunjucks into Alpine, including components, templates, state, effects, props and events, forms, styling, routing, rendering mode, and tests, while keeping behavior and accessibility the same. Distinct from [[nunjucks-programming]] and [[alpine-programming]] (writing in the framework itself), [[web-framework-from-alpine-into-nunjucks]] (the reverse direction), [[refactoring]] (restructuring code within one framework), and [[programming-from-javascript-into-typescript]] (converting a language, not a framework).
---

# Web Framework from Nunjucks into Alpine

Convert a web UI written in Nunjucks into Alpine. The goal is **the same
behavior, accessibility, and look in idiomatic Alpine**, not a line-by-line
transliteration. Frameworks differ most in how they track change, so a
literal translation of syntax usually runs but behaves differently, or fights
the target's model. The facts below summarize each framework's usual
approach; confirm details against the versions in use (Nunjucks: https://mozilla.github.io/nunjucks/,
Alpine: https://alpinejs.dev/).

## Pair-specific notes

Both can live in server-rendered HTML. Keep the Nunjucks templates for markup, and add `x-data` regions only where interactivity is needed. Variables rendered by Nunjucks can seed Alpine state, so escape them carefully when writing them into attributes.

## Input required

- **The source code**: components, routes, shared state, and styles, with the
  Nunjucks version.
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
   Nunjucks and Alpine versions apply?
2. Must both frameworks run side by side during the migration?
3. Is the application rendered on the server, statically generated, or
   client-only?
4. Which tests, designs, or screenshots define correct behavior?
5. Which libraries (UI kit, state, forms, routing) need replacements?

## How the two frameworks differ

| Concept | Nunjucks | Alpine |
|---|---|---|
| Kind | JavaScript template engine inspired by Jinja2; not a UI framework | lightweight library that adds behavior to server-rendered HTML through attributes |
| Source files | template files (often `.njk`) with `{% %}` tags and `{{ }}` output | plain HTML with `x-` attributes; no component files and no build step required |
| Templates | `{% if %}`, `{% for %}`, `{% extends %}`, `{% block %}`, `{% include %}`, macros, and filters, with autoescaping on by default | directives such as `x-data`, `x-show`, `x-if` and `x-for` (on `<template>` elements), `x-bind` (`:`), `x-on` (`@`), `x-text`, and `x-model` |
| Reactivity | none: output is rendered to a string once, on the server or at build time, with no client-side updates | proxy-based reactive data declared in `x-data`, updating the DOM directly |
| State | a context object passed to `render`, plus `{% set %}` variables | `x-data` objects, `Alpine.data` for reusable components, and `Alpine.store` for global state |
| Derived values | filters and values computed before rendering | JavaScript getters in `x-data`, or inline expressions |
| Effects and lifecycle | none; behavior lives in separate client JavaScript | `x-effect`, `x-init`, and `$watch` |
| Props | variables in the render context; macros take arguments | no formal props; pass values through `x-data` arguments or data attributes |
| Events | none in the template; attach handlers with client JavaScript | `x-on` (`@event`), and `$dispatch` for custom events |
| Children | blocks, `{% include %}`, and `{% call %}` with macros | no slot system; reuse markup with server-side includes |
| Forms | none | `x-model` |
| Shared state | global variables and template inheritance | `Alpine.store`, and nested `x-data` scopes inherit from their ancestors |
| Styling | plain CSS linked from the layout | plain CSS, with `x-transition` for transitions |
| Routing and rendering | handled by the host (an Express server or a static site generator such as Eleventy) | none; the server handles routing |
| Testing | render templates with fixed contexts and compare the HTML | browser-level tests (for example Playwright), since behavior lives in the HTML |
| Build | used inside a static site generator or called from a Node server | a script tag or an npm package; no compiler required |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   application, migrate incrementally: mount Alpine components inside
   Nunjucks pages (or the reverse), convert route by route or leaf component by
   leaf component, and retire Nunjucks last.
2. **Inventory the source.** List components with their props, events, and
   slots or children; shared state; routes and data loading; global styles;
   and third-party libraries.
3. **Pin behavior first.** Run existing tests, and add component, end-to-end,
   or screenshot tests for anything untested. These define "done".
   See [[unit-testing]].
4. **Map dependencies.** For each Nunjucks library, choose a Alpine
   equivalent, a framework-neutral library, or a thin wrapper. Do not assume
   an equivalent exists; check maintenance and licensing.
5. **Map state and data flow.** Draw which component owns each piece of
   state, what is derived, and what is shared. Decide the Alpine home for each
   (`x-data` objects, `Alpine.data` for reusable components, and `Alpine.store` for global state).
6. **Convert leaf components first.** Convert presentation components, then
   containers, then pages and routing. Keep each component's props, events,
   and markup contract stable.
7. **Re-express idioms.** Use Alpine's own constructs for effects, form
   bindings, and shared state; do not simulate Nunjucks patterns inside
   Alpine.
8. **Check the difference hazards** (next section) and decide each one.
9. **Verify.** Compare behavior, keyboard and screen-reader use, rendered
   HTML, network calls, and visual output side by side. Measure bundle size,
   load time, and rendering performance.
10. **Clean up.** Remove adapters and the old framework from the build,
    update documentation and CI, and record intentional differences. See
    [[code-review-checklist]].

## Difference hazards

- **Reactivity.** Nunjucks: none: output is rendered to a string once, on the server or at build time, with no client-side updates. Alpine: proxy-based reactive data declared in `x-data`, updating the DOM directly. Do not translate hook for hook or directive for directive; restate what depends on what, then use the target's update model.
- **Templates.** Nunjucks: `{% if %}`, `{% for %}`, `{% extends %}`, `{% block %}`, `{% include %}`, macros, and filters, with autoescaping on by default. Alpine: directives such as `x-data`, `x-show`, `x-if` and `x-for` (on `<template>` elements), `x-bind` (`:`), `x-on` (`@`), `x-text`, and `x-model`. Convert conditions, loops, and keys deliberately; keyed lists in particular must keep stable identity, or focus, scroll position, and input state will reset.
- **State.** Nunjucks: a context object passed to `render`, plus `{% set %}` variables. Alpine: `x-data` objects, `Alpine.data` for reusable components, and `Alpine.store` for global state. Derived values: filters and values computed before rendering becomes JavaScript getters in `x-data`, or inline expressions. Keep one source of truth, and avoid copying derived data into separate state.
- **Effects and lifecycle.** Nunjucks: none; behavior lives in separate client JavaScript. Alpine: `x-effect`, `x-init`, and `$watch`. Check cleanup of timers, listeners, and subscriptions, and what runs on the server compared with the client.
- **Props, events, and children.** Props: variables in the render context; macros take arguments become no formal props; pass values through `x-data` arguments or data attributes. Events: none in the template; attach handlers with client JavaScript become `x-on` (`@event`), and `$dispatch` for custom events. Children: blocks, `{% include %}`, and `{% call %}` with macros become no slot system; reuse markup with server-side includes. Keep each component's public contract the same.
- **Forms and two-way binding.** Nunjucks: none. Alpine: `x-model`. Check validation, focus handling, IME input, and when a field's value commits.
- **Sharing state.** Nunjucks: global variables and template inheritance. Alpine: `Alpine.store`, and nested `x-data` scopes inherit from their ancestors. Map the scope and lifetime of each shared value, not only its API.
- **Styling.** Nunjucks: plain CSS linked from the layout. Alpine: plain CSS, with `x-transition` for transitions. Check selector specificity, scoping, and global styles after the move, and compare screenshots.
- **Routing and rendering.** Nunjucks: handled by the host (an Express server or a static site generator such as Eleventy). Alpine: none; the server handles routing. Decide server rendering, static generation, or client rendering explicitly, and check hydration, data loading, and SEO-relevant markup.
- **No client behavior in the source.** Nunjucks only produces HTML, so any interactivity lives in separate JavaScript. Decide which template parts become components, and move that script into component state and handlers.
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
CONVERSION NOTES — Nunjucks to Alpine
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

- Are the Nunjucks and Alpine versions stated or assumed?
- Does every hazard above have a decision?
- Is each library mapped to a real, checked Alpine option or flagged?
- Is state ownership explicit, with no duplicated derived state?
- Do accessibility, routing, and rendering mode match the source?
- Are intentional differences listed?

## Common pitfalls

- **Transliterating syntax** while keeping Nunjucks's mental model.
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

> Convert this Nunjucks component into Alpine. It shows a searchable list of
> items, lets the user delete an item, and loads the data from an API. Keep
> the same props and events, tell me which libraries to use in Alpine, and
> list every place where the two frameworks behave differently.

## Learn more

- Nunjucks: [https://mozilla.github.io/nunjucks/](https://mozilla.github.io/nunjucks/) for the official documentation.
- Alpine: [https://alpinejs.dev/](https://alpinejs.dev/) for the official documentation.
- [[nunjucks-programming]] for Nunjucks.
- [[alpine-programming]] for Alpine.
- [[web-framework-from-alpine-into-nunjucks]] for the reverse direction.
- [[refactoring]] for restructuring within one framework.
- [[unit-testing]] for tests, and [[web-content-accessibility-guidelines]]
  for accessibility.
- [[code-review-checklist]] for reviewing the result.
