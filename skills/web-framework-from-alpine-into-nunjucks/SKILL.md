---
name: web-framework-from-alpine-into-nunjucks
description: Use when asked to convert, port, migrate, or rewrite a web UI from Alpine into Nunjucks, including components, templates, state, effects, props and events, forms, styling, routing, rendering mode, and tests, while keeping behavior and accessibility the same. Distinct from [[alpine-programming]] and [[nunjucks-programming]] (writing in the framework itself), [[web-framework-from-nunjucks-into-alpine]] (the reverse direction), [[refactoring]] (restructuring code within one framework), and [[programming-from-javascript-into-typescript]] (converting a language, not a framework).
---

# Web Framework from Alpine into Nunjucks

Convert a web UI written in Alpine into Nunjucks. The goal is **the same
behavior, accessibility, and look in idiomatic Nunjucks**, not a line-by-line
transliteration. Frameworks differ most in how they track change, so a
literal translation of syntax usually runs but behaves differently, or fights
the target's model. The facts below summarize each framework's usual
approach; confirm details against the versions in use (Alpine: https://alpinejs.dev/,
Nunjucks: https://mozilla.github.io/nunjucks/).

## Pair-specific notes

Nunjucks renders HTML once, so move static structure into templates (blocks, includes, macros) and keep the interactive `x-` behavior in the output markup or in client JavaScript. Conditions that depended on client state cannot be expressed in Nunjucks.

## Input required

- **The source code**: components, routes, shared state, and styles, with the
  Alpine version.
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
   Alpine and Nunjucks versions apply?
2. Must both frameworks run side by side during the migration?
3. Is the application rendered on the server, statically generated, or
   client-only?
4. Which tests, designs, or screenshots define correct behavior?
5. Which libraries (UI kit, state, forms, routing) need replacements?

## How the two frameworks differ

| Concept | Alpine | Nunjucks |
|---|---|---|
| Kind | lightweight library that adds behavior to server-rendered HTML through attributes | JavaScript template engine inspired by Jinja2; not a UI framework |
| Source files | plain HTML with `x-` attributes; no component files and no build step required | template files (often `.njk`) with `{% %}` tags and `{{ }}` output |
| Templates | directives such as `x-data`, `x-show`, `x-if` and `x-for` (on `<template>` elements), `x-bind` (`:`), `x-on` (`@`), `x-text`, and `x-model` | `{% if %}`, `{% for %}`, `{% extends %}`, `{% block %}`, `{% include %}`, macros, and filters, with autoescaping on by default |
| Reactivity | proxy-based reactive data declared in `x-data`, updating the DOM directly | none: output is rendered to a string once, on the server or at build time, with no client-side updates |
| State | `x-data` objects, `Alpine.data` for reusable components, and `Alpine.store` for global state | a context object passed to `render`, plus `{% set %}` variables |
| Derived values | JavaScript getters in `x-data`, or inline expressions | filters and values computed before rendering |
| Effects and lifecycle | `x-effect`, `x-init`, and `$watch` | none; behavior lives in separate client JavaScript |
| Props | no formal props; pass values through `x-data` arguments or data attributes | variables in the render context; macros take arguments |
| Events | `x-on` (`@event`), and `$dispatch` for custom events | none in the template; attach handlers with client JavaScript |
| Children | no slot system; reuse markup with server-side includes | blocks, `{% include %}`, and `{% call %}` with macros |
| Forms | `x-model` | none |
| Shared state | `Alpine.store`, and nested `x-data` scopes inherit from their ancestors | global variables and template inheritance |
| Styling | plain CSS, with `x-transition` for transitions | plain CSS linked from the layout |
| Routing and rendering | none; the server handles routing | handled by the host (an Express server or a static site generator such as Eleventy) |
| Testing | browser-level tests (for example Playwright), since behavior lives in the HTML | render templates with fixed contexts and compare the HTML |
| Build | a script tag or an npm package; no compiler required | used inside a static site generator or called from a Node server |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   application, migrate incrementally: mount Nunjucks components inside
   Alpine pages (or the reverse), convert route by route or leaf component by
   leaf component, and retire Alpine last.
2. **Inventory the source.** List components with their props, events, and
   slots or children; shared state; routes and data loading; global styles;
   and third-party libraries.
3. **Pin behavior first.** Run existing tests, and add component, end-to-end,
   or screenshot tests for anything untested. These define "done".
   See [[unit-testing]].
4. **Map dependencies.** For each Alpine library, choose a Nunjucks
   equivalent, a framework-neutral library, or a thin wrapper. Do not assume
   an equivalent exists; check maintenance and licensing.
5. **Map state and data flow.** Draw which component owns each piece of
   state, what is derived, and what is shared. Decide the Nunjucks home for each
   (a context object passed to `render`, plus `{% set %}` variables).
6. **Convert leaf components first.** Convert presentation components, then
   containers, then pages and routing. Keep each component's props, events,
   and markup contract stable.
7. **Re-express idioms.** Use Nunjucks's own constructs for effects, form
   bindings, and shared state; do not simulate Alpine patterns inside
   Nunjucks.
8. **Check the difference hazards** (next section) and decide each one.
9. **Verify.** Compare behavior, keyboard and screen-reader use, rendered
   HTML, network calls, and visual output side by side. Measure bundle size,
   load time, and rendering performance.
10. **Clean up.** Remove adapters and the old framework from the build,
    update documentation and CI, and record intentional differences. See
    [[code-review-checklist]].

## Difference hazards

- **Reactivity.** Alpine: proxy-based reactive data declared in `x-data`, updating the DOM directly. Nunjucks: none: output is rendered to a string once, on the server or at build time, with no client-side updates. Do not translate hook for hook or directive for directive; restate what depends on what, then use the target's update model.
- **Templates.** Alpine: directives such as `x-data`, `x-show`, `x-if` and `x-for` (on `<template>` elements), `x-bind` (`:`), `x-on` (`@`), `x-text`, and `x-model`. Nunjucks: `{% if %}`, `{% for %}`, `{% extends %}`, `{% block %}`, `{% include %}`, macros, and filters, with autoescaping on by default. Convert conditions, loops, and keys deliberately; keyed lists in particular must keep stable identity, or focus, scroll position, and input state will reset.
- **State.** Alpine: `x-data` objects, `Alpine.data` for reusable components, and `Alpine.store` for global state. Nunjucks: a context object passed to `render`, plus `{% set %}` variables. Derived values: JavaScript getters in `x-data`, or inline expressions becomes filters and values computed before rendering. Keep one source of truth, and avoid copying derived data into separate state.
- **Effects and lifecycle.** Alpine: `x-effect`, `x-init`, and `$watch`. Nunjucks: none; behavior lives in separate client JavaScript. Check cleanup of timers, listeners, and subscriptions, and what runs on the server compared with the client.
- **Props, events, and children.** Props: no formal props; pass values through `x-data` arguments or data attributes become variables in the render context; macros take arguments. Events: `x-on` (`@event`), and `$dispatch` for custom events become none in the template; attach handlers with client JavaScript. Children: no slot system; reuse markup with server-side includes become blocks, `{% include %}`, and `{% call %}` with macros. Keep each component's public contract the same.
- **Forms and two-way binding.** Alpine: `x-model`. Nunjucks: none. Check validation, focus handling, IME input, and when a field's value commits.
- **Sharing state.** Alpine: `Alpine.store`, and nested `x-data` scopes inherit from their ancestors. Nunjucks: global variables and template inheritance. Map the scope and lifetime of each shared value, not only its API.
- **Styling.** Alpine: plain CSS, with `x-transition` for transitions. Nunjucks: plain CSS linked from the layout. Check selector specificity, scoping, and global styles after the move, and compare screenshots.
- **Routing and rendering.** Alpine: none; the server handles routing. Nunjucks: handled by the host (an Express server or a static site generator such as Eleventy). Decide server rendering, static generation, or client rendering explicitly, and check hydration, data loading, and SEO-relevant markup.
- **No client behavior in the target.** Nunjucks renders HTML once, with no client-side state. Interactive parts must stay in separate client JavaScript, or move to a client framework; decide that before converting.
- **State lives in HTML attributes.** Alpine components are marked by `x-data` regions inside server-rendered pages, so find each region, name it, and give it explicit props and events before converting it.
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
CONVERSION NOTES — Alpine to Nunjucks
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

- Are the Alpine and Nunjucks versions stated or assumed?
- Does every hazard above have a decision?
- Is each library mapped to a real, checked Nunjucks option or flagged?
- Is state ownership explicit, with no duplicated derived state?
- Do accessibility, routing, and rendering mode match the source?
- Are intentional differences listed?

## Common pitfalls

- **Transliterating syntax** while keeping Alpine's mental model.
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

> Convert this Alpine component into Nunjucks. It shows a searchable list of
> items, lets the user delete an item, and loads the data from an API. Keep
> the same props and events, tell me which libraries to use in Nunjucks, and
> list every place where the two frameworks behave differently.

## Learn more

- Alpine: [https://alpinejs.dev/](https://alpinejs.dev/) for the official documentation.
- Nunjucks: [https://mozilla.github.io/nunjucks/](https://mozilla.github.io/nunjucks/) for the official documentation.
- [[alpine-programming]] for Alpine.
- [[nunjucks-programming]] for Nunjucks.
- [[web-framework-from-nunjucks-into-alpine]] for the reverse direction.
- [[refactoring]] for restructuring within one framework.
- [[unit-testing]] for tests, and [[web-content-accessibility-guidelines]]
  for accessibility.
- [[code-review-checklist]] for reviewing the result.
