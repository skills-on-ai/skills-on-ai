---
name: web-framework-from-alpine-into-angular
description: Use when asked to convert, port, migrate, or rewrite a web UI from Alpine into Angular, including components, templates, state, effects, props and events, forms, styling, routing, rendering mode, and tests, while keeping behavior and accessibility the same. Distinct from [[alpine-programming]] and [[angular-programming]] (writing in the framework itself), [[web-framework-from-angular-into-alpine]] (the reverse direction), [[refactoring]] (restructuring code within one framework), and [[programming-from-javascript-into-typescript]] (converting a language, not a framework).
---

# Web Framework from Alpine into Angular

Convert a web UI written in Alpine into Angular. The goal is **the same
behavior, accessibility, and look in idiomatic Angular**, not a line-by-line
transliteration. Frameworks differ most in how they track change, so a
literal translation of syntax usually runs but behaves differently, or fights
the target's model. The facts below summarize each framework's usual
approach; confirm details against the versions in use (Alpine: https://alpinejs.dev/,
Angular: https://angular.dev/).

## Input required

- **The source code**: components, routes, shared state, and styles, with the
  Alpine version.
- **The target**: Angular version, language (JavaScript or TypeScript), and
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
   Alpine and Angular versions apply?
2. Must both frameworks run side by side during the migration?
3. Is the application rendered on the server, statically generated, or
   client-only?
4. Which tests, designs, or screenshots define correct behavior?
5. Which libraries (UI kit, state, forms, routing) need replacements?

## How the two frameworks differ

| Concept | Alpine | Angular |
|---|---|---|
| Kind | lightweight library that adds behavior to server-rendered HTML through attributes | full, opinionated TypeScript framework with CLI, routing, forms, HTTP client, and dependency injection included |
| Source files | plain HTML with `x-` attributes; no component files and no build step required | TypeScript classes with an `@Component` decorator, a template, and styles (separate files or inline) |
| Templates | directives such as `x-data`, `x-show`, `x-if` and `x-for` (on `<template>` elements), `x-bind` (`:`), `x-on` (`@`), `x-text`, and `x-model` | HTML templates with bindings (`[prop]`, `(event)`, `[(ngModel)]`) and control flow (`@if` and `@for` in recent versions; `*ngIf` and `*ngFor` in older ones) |
| Reactivity | proxy-based reactive data declared in `x-data`, updating the DOM directly | change detection (zone.js-based by default), with signals as the newer reactive primitive and RxJS observables for asynchronous streams |
| State | `x-data` objects, `Alpine.data` for reusable components, and `Alpine.store` for global state | component fields, signals, injectable services, RxJS, or NgRx for large applications |
| Derived values | JavaScript getters in `x-data`, or inline expressions | `computed` signals, pure pipes, or getters |
| Effects and lifecycle | `x-effect`, `x-init`, and `$watch` | `effect`, lifecycle hooks such as `ngOnInit` and `ngOnDestroy`, and RxJS subscriptions |
| Props | no formal props; pass values through `x-data` arguments or data attributes | `@Input()` or signal `input()` |
| Events | `x-on` (`@event`), and `$dispatch` for custom events | `@Output()` with `EventEmitter`, or `output()` |
| Children | no slot system; reuse markup with server-side includes | content projection with `<ng-content>` |
| Forms | `x-model` | `[(ngModel)]` (FormsModule) or reactive forms |
| Shared state | `Alpine.store`, and nested `x-data` scopes inherit from their ancestors | injectable services provided through dependency injection |
| Styling | plain CSS, with `x-transition` for transitions | component-scoped styles through view encapsulation |
| Routing and rendering | none; the server handles routing | the built-in Angular Router |
| Testing | browser-level tests (for example Playwright), since behavior lives in the HTML | Jasmine-style tests run through the Angular CLI (`ng test`) |
| Build | a script tag or an npm package; no compiler required | the Angular CLI (`ng`) |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   application, migrate incrementally: mount Angular components inside
   Alpine pages (or the reverse), convert route by route or leaf component by
   leaf component, and retire Alpine last.
2. **Inventory the source.** List components with their props, events, and
   slots or children; shared state; routes and data loading; global styles;
   and third-party libraries.
3. **Pin behavior first.** Run existing tests, and add component, end-to-end,
   or screenshot tests for anything untested. These define "done".
   See [[unit-testing]].
4. **Map dependencies.** For each Alpine library, choose a Angular
   equivalent, a framework-neutral library, or a thin wrapper. Do not assume
   an equivalent exists; check maintenance and licensing.
5. **Map state and data flow.** Draw which component owns each piece of
   state, what is derived, and what is shared. Decide the Angular home for each
   (component fields, signals, injectable services, RxJS, or NgRx for large applications).
6. **Convert leaf components first.** Convert presentation components, then
   containers, then pages and routing. Keep each component's props, events,
   and markup contract stable.
7. **Re-express idioms.** Use Angular's own constructs for effects, form
   bindings, and shared state; do not simulate Alpine patterns inside
   Angular.
8. **Check the difference hazards** (next section) and decide each one.
9. **Verify.** Compare behavior, keyboard and screen-reader use, rendered
   HTML, network calls, and visual output side by side. Measure bundle size,
   load time, and rendering performance.
10. **Clean up.** Remove adapters and the old framework from the build,
    update documentation and CI, and record intentional differences. See
    [[code-review-checklist]].

## Difference hazards

- **Reactivity.** Alpine: proxy-based reactive data declared in `x-data`, updating the DOM directly. Angular: change detection (zone.js-based by default), with signals as the newer reactive primitive and RxJS observables for asynchronous streams. Do not translate hook for hook or directive for directive; restate what depends on what, then use the target's update model. Decide early between signals and RxJS for each piece of state.
- **Templates.** Alpine: directives such as `x-data`, `x-show`, `x-if` and `x-for` (on `<template>` elements), `x-bind` (`:`), `x-on` (`@`), `x-text`, and `x-model`. Angular: HTML templates with bindings (`[prop]`, `(event)`, `[(ngModel)]`) and control flow (`@if` and `@for` in recent versions; `*ngIf` and `*ngFor` in older ones). Convert conditions, loops, and keys deliberately; keyed lists in particular must keep stable identity, or focus, scroll position, and input state will reset.
- **State.** Alpine: `x-data` objects, `Alpine.data` for reusable components, and `Alpine.store` for global state. Angular: component fields, signals, injectable services, RxJS, or NgRx for large applications. Derived values: JavaScript getters in `x-data`, or inline expressions becomes `computed` signals, pure pipes, or getters. Keep one source of truth, and avoid copying derived data into separate state.
- **Effects and lifecycle.** Alpine: `x-effect`, `x-init`, and `$watch`. Angular: `effect`, lifecycle hooks such as `ngOnInit` and `ngOnDestroy`, and RxJS subscriptions. Check cleanup of timers, listeners, and subscriptions, and what runs on the server compared with the client.
- **Props, events, and children.** Props: no formal props; pass values through `x-data` arguments or data attributes become `@Input()` or signal `input()`. Events: `x-on` (`@event`), and `$dispatch` for custom events become `@Output()` with `EventEmitter`, or `output()`. Children: no slot system; reuse markup with server-side includes become content projection with `<ng-content>`. Keep each component's public contract the same.
- **Forms and two-way binding.** Alpine: `x-model`. Angular: `[(ngModel)]` (FormsModule) or reactive forms. Check validation, focus handling, IME input, and when a field's value commits.
- **Sharing state.** Alpine: `Alpine.store`, and nested `x-data` scopes inherit from their ancestors. Angular: injectable services provided through dependency injection. Map the scope and lifetime of each shared value, not only its API.
- **Styling.** Alpine: plain CSS, with `x-transition` for transitions. Angular: component-scoped styles through view encapsulation. Check selector specificity, scoping, and global styles after the move, and compare screenshots.
- **Routing and rendering.** Alpine: none; the server handles routing. Angular: the built-in Angular Router. Decide server rendering, static generation, or client rendering explicitly, and check hydration, data loading, and SEO-relevant markup.
- **State lives in HTML attributes.** Alpine components are marked by `x-data` regions inside server-rendered pages, so find each region, name it, and give it explicit props and events before converting it.
- **Accessibility.** Re-test keyboard navigation, focus order, labels, and live regions; conversions often drop attributes silently. See [[web-content-accessibility-guidelines]].

## Output format

Choose the shape that fits the request:

- **Converted component**: the Angular code in fenced blocks, with a short
  list of intentional differences.
- **Migration plan**: scope, strategy, component order, dependency mapping,
  state map, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — Alpine to Angular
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
  a Angular feature exists, say so and point to the official documentation.
- **Keep URLs, markup contracts, and data formats stable** unless a change is
  agreed.
- **Flag what cannot be verified**, such as performance or server behavior,
  instead of guessing.

## Self-check before answering

- Are the Alpine and Angular versions stated or assumed?
- Does every hazard above have a decision?
- Is each library mapped to a real, checked Angular option or flagged?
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

> Convert this Alpine component into Angular. It shows a searchable list of
> items, lets the user delete an item, and loads the data from an API. Keep
> the same props and events, tell me which libraries to use in Angular, and
> list every place where the two frameworks behave differently.

## Learn more

- Alpine: [https://alpinejs.dev/](https://alpinejs.dev/) for the official documentation.
- Angular: [https://angular.dev/](https://angular.dev/) for the official documentation.
- [[alpine-programming]] for Alpine.
- [[angular-programming]] for Angular.
- [[web-framework-from-angular-into-alpine]] for the reverse direction.
- [[refactoring]] for restructuring within one framework.
- [[unit-testing]] for tests, and [[web-content-accessibility-guidelines]]
  for accessibility.
- [[code-review-checklist]] for reviewing the result.
