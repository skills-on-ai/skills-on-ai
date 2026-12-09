---
name: web-framework-from-nunjucks-into-angular
description: Use when asked to convert, port, migrate, or rewrite a web UI from Nunjucks into Angular, including components, templates, state, effects, props and events, forms, styling, routing, rendering mode, and tests, while keeping behavior and accessibility the same. Distinct from [[nunjucks-programming]] and [[angular-programming]] (writing in the framework itself), [[web-framework-from-angular-into-nunjucks]] (the reverse direction), [[refactoring]] (restructuring code within one framework), and [[programming-from-javascript-into-typescript]] (converting a language, not a framework).
---

# Web Framework from Nunjucks into Angular

Convert a web UI written in Nunjucks into Angular. The goal is **the same
behavior, accessibility, and look in idiomatic Angular**, not a line-by-line
transliteration. Frameworks differ most in how they track change, so a
literal translation of syntax usually runs but behaves differently, or fights
the target's model. The facts below summarize each framework's usual
approach; confirm details against the versions in use (Nunjucks: https://mozilla.github.io/nunjucks/,
Angular: https://angular.dev/).

## Input required

- **The source code**: components, routes, shared state, and styles, with the
  Nunjucks version.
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
   Nunjucks and Angular versions apply?
2. Must both frameworks run side by side during the migration?
3. Is the application rendered on the server, statically generated, or
   client-only?
4. Which tests, designs, or screenshots define correct behavior?
5. Which libraries (UI kit, state, forms, routing) need replacements?

## How the two frameworks differ

| Concept | Nunjucks | Angular |
|---|---|---|
| Kind | JavaScript template engine inspired by Jinja2; not a UI framework | full, opinionated TypeScript framework with CLI, routing, forms, HTTP client, and dependency injection included |
| Source files | template files (often `.njk`) with `{% %}` tags and `{{ }}` output | TypeScript classes with an `@Component` decorator, a template, and styles (separate files or inline) |
| Templates | `{% if %}`, `{% for %}`, `{% extends %}`, `{% block %}`, `{% include %}`, macros, and filters, with autoescaping on by default | HTML templates with bindings (`[prop]`, `(event)`, `[(ngModel)]`) and control flow (`@if` and `@for` in recent versions; `*ngIf` and `*ngFor` in older ones) |
| Reactivity | none: output is rendered to a string once, on the server or at build time, with no client-side updates | change detection (zone.js-based by default), with signals as the newer reactive primitive and RxJS observables for asynchronous streams |
| State | a context object passed to `render`, plus `{% set %}` variables | component fields, signals, injectable services, RxJS, or NgRx for large applications |
| Derived values | filters and values computed before rendering | `computed` signals, pure pipes, or getters |
| Effects and lifecycle | none; behavior lives in separate client JavaScript | `effect`, lifecycle hooks such as `ngOnInit` and `ngOnDestroy`, and RxJS subscriptions |
| Props | variables in the render context; macros take arguments | `@Input()` or signal `input()` |
| Events | none in the template; attach handlers with client JavaScript | `@Output()` with `EventEmitter`, or `output()` |
| Children | blocks, `{% include %}`, and `{% call %}` with macros | content projection with `<ng-content>` |
| Forms | none | `[(ngModel)]` (FormsModule) or reactive forms |
| Shared state | global variables and template inheritance | injectable services provided through dependency injection |
| Styling | plain CSS linked from the layout | component-scoped styles through view encapsulation |
| Routing and rendering | handled by the host (an Express server or a static site generator such as Eleventy) | the built-in Angular Router |
| Testing | render templates with fixed contexts and compare the HTML | Jasmine-style tests run through the Angular CLI (`ng test`) |
| Build | used inside a static site generator or called from a Node server | the Angular CLI (`ng`) |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   application, migrate incrementally: mount Angular components inside
   Nunjucks pages (or the reverse), convert route by route or leaf component by
   leaf component, and retire Nunjucks last.
2. **Inventory the source.** List components with their props, events, and
   slots or children; shared state; routes and data loading; global styles;
   and third-party libraries.
3. **Pin behavior first.** Run existing tests, and add component, end-to-end,
   or screenshot tests for anything untested. These define "done".
   See [[unit-testing]].
4. **Map dependencies.** For each Nunjucks library, choose a Angular
   equivalent, a framework-neutral library, or a thin wrapper. Do not assume
   an equivalent exists; check maintenance and licensing.
5. **Map state and data flow.** Draw which component owns each piece of
   state, what is derived, and what is shared. Decide the Angular home for each
   (component fields, signals, injectable services, RxJS, or NgRx for large applications).
6. **Convert leaf components first.** Convert presentation components, then
   containers, then pages and routing. Keep each component's props, events,
   and markup contract stable.
7. **Re-express idioms.** Use Angular's own constructs for effects, form
   bindings, and shared state; do not simulate Nunjucks patterns inside
   Angular.
8. **Check the difference hazards** (next section) and decide each one.
9. **Verify.** Compare behavior, keyboard and screen-reader use, rendered
   HTML, network calls, and visual output side by side. Measure bundle size,
   load time, and rendering performance.
10. **Clean up.** Remove adapters and the old framework from the build,
    update documentation and CI, and record intentional differences. See
    [[code-review-checklist]].

## Difference hazards

- **Reactivity.** Nunjucks: none: output is rendered to a string once, on the server or at build time, with no client-side updates. Angular: change detection (zone.js-based by default), with signals as the newer reactive primitive and RxJS observables for asynchronous streams. Do not translate hook for hook or directive for directive; restate what depends on what, then use the target's update model. Decide early between signals and RxJS for each piece of state.
- **Templates.** Nunjucks: `{% if %}`, `{% for %}`, `{% extends %}`, `{% block %}`, `{% include %}`, macros, and filters, with autoescaping on by default. Angular: HTML templates with bindings (`[prop]`, `(event)`, `[(ngModel)]`) and control flow (`@if` and `@for` in recent versions; `*ngIf` and `*ngFor` in older ones). Convert conditions, loops, and keys deliberately; keyed lists in particular must keep stable identity, or focus, scroll position, and input state will reset.
- **State.** Nunjucks: a context object passed to `render`, plus `{% set %}` variables. Angular: component fields, signals, injectable services, RxJS, or NgRx for large applications. Derived values: filters and values computed before rendering becomes `computed` signals, pure pipes, or getters. Keep one source of truth, and avoid copying derived data into separate state.
- **Effects and lifecycle.** Nunjucks: none; behavior lives in separate client JavaScript. Angular: `effect`, lifecycle hooks such as `ngOnInit` and `ngOnDestroy`, and RxJS subscriptions. Check cleanup of timers, listeners, and subscriptions, and what runs on the server compared with the client.
- **Props, events, and children.** Props: variables in the render context; macros take arguments become `@Input()` or signal `input()`. Events: none in the template; attach handlers with client JavaScript become `@Output()` with `EventEmitter`, or `output()`. Children: blocks, `{% include %}`, and `{% call %}` with macros become content projection with `<ng-content>`. Keep each component's public contract the same.
- **Forms and two-way binding.** Nunjucks: none. Angular: `[(ngModel)]` (FormsModule) or reactive forms. Check validation, focus handling, IME input, and when a field's value commits.
- **Sharing state.** Nunjucks: global variables and template inheritance. Angular: injectable services provided through dependency injection. Map the scope and lifetime of each shared value, not only its API.
- **Styling.** Nunjucks: plain CSS linked from the layout. Angular: component-scoped styles through view encapsulation. Check selector specificity, scoping, and global styles after the move, and compare screenshots.
- **Routing and rendering.** Nunjucks: handled by the host (an Express server or a static site generator such as Eleventy). Angular: the built-in Angular Router. Decide server rendering, static generation, or client rendering explicitly, and check hydration, data loading, and SEO-relevant markup.
- **No client behavior in the source.** Nunjucks only produces HTML, so any interactivity lives in separate JavaScript. Decide which template parts become components, and move that script into component state and handlers.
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
CONVERSION NOTES — Nunjucks to Angular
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

- Are the Nunjucks and Angular versions stated or assumed?
- Does every hazard above have a decision?
- Is each library mapped to a real, checked Angular option or flagged?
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

> Convert this Nunjucks component into Angular. It shows a searchable list of
> items, lets the user delete an item, and loads the data from an API. Keep
> the same props and events, tell me which libraries to use in Angular, and
> list every place where the two frameworks behave differently.

## Learn more

- Nunjucks: [https://mozilla.github.io/nunjucks/](https://mozilla.github.io/nunjucks/) for the official documentation.
- Angular: [https://angular.dev/](https://angular.dev/) for the official documentation.
- [[nunjucks-programming]] for Nunjucks.
- [[angular-programming]] for Angular.
- [[web-framework-from-angular-into-nunjucks]] for the reverse direction.
- [[refactoring]] for restructuring within one framework.
- [[unit-testing]] for tests, and [[web-content-accessibility-guidelines]]
  for accessibility.
- [[code-review-checklist]] for reviewing the result.
