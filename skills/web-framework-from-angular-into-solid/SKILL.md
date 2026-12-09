---
name: web-framework-from-angular-into-solid
description: Use when asked to convert, port, migrate, or rewrite a web UI from Angular into Solid, including components, templates, state, effects, props and events, forms, styling, routing, rendering mode, and tests, while keeping behavior and accessibility the same. Distinct from [[angular-programming]] and [[solid-programming]] (writing in the framework itself), [[web-framework-from-solid-into-angular]] (the reverse direction), [[refactoring]] (restructuring code within one framework), and [[programming-from-javascript-into-typescript]] (converting a language, not a framework).
---

# Web Framework from Angular into Solid

Convert a web UI written in Angular into Solid. The goal is **the same
behavior, accessibility, and look in idiomatic Solid**, not a line-by-line
transliteration. Frameworks differ most in how they track change, so a
literal translation of syntax usually runs but behaves differently, or fights
the target's model. The facts below summarize each framework's usual
approach; confirm details against the versions in use (Angular: https://angular.dev/,
Solid: https://www.solidjs.com/).

## Input required

- **The source code**: components, routes, shared state, and styles, with the
  Angular version.
- **The target**: Solid version, language (JavaScript or TypeScript), and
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
   Angular and Solid versions apply?
2. Must both frameworks run side by side during the migration?
3. Is the application rendered on the server, statically generated, or
   client-only?
4. Which tests, designs, or screenshots define correct behavior?
5. Which libraries (UI kit, state, forms, routing) need replacements?

## How the two frameworks differ

| Concept | Angular | Solid |
|---|---|---|
| Kind | full, opinionated TypeScript framework with CLI, routing, forms, HTTP client, and dependency injection included | UI library with fine-grained reactivity and no virtual DOM; SolidStart is the meta-framework |
| Source files | TypeScript classes with an `@Component` decorator, a template, and styles (separate files or inline) | `.jsx` or `.tsx` components |
| Templates | HTML templates with bindings (`[prop]`, `(event)`, `[(ngModel)]`) and control flow (`@if` and `@for` in recent versions; `*ngIf` and `*ngFor` in older ones) | JSX compiled to direct DOM updates, with control flow through `<Show>`, `<For>`, and `<Switch>` components |
| Reactivity | change detection (zone.js-based by default), with signals as the newer reactive primitive and RxJS observables for asynchronous streams | signals: component functions run once, and only the expressions that read a signal re-run |
| State | component fields, signals, injectable services, RxJS, or NgRx for large applications | `createSignal` and `createStore` |
| Derived values | `computed` signals, pure pipes, or getters | `createMemo`, or plain functions that read signals |
| Effects and lifecycle | `effect`, lifecycle hooks such as `ngOnInit` and `ngOnDestroy`, and RxJS subscriptions | `createEffect` (dependencies tracked automatically), `onMount`, and `onCleanup` |
| Props | `@Input()` or signal `input()` | a props object that must not be destructured, or reactivity is lost |
| Events | `@Output()` with `EventEmitter`, or `output()` | JSX handlers such as `onClick` |
| Children | content projection with `<ng-content>` | `props.children` and the `children` helper |
| Forms | `[(ngModel)]` (FormsModule) or reactive forms | a value plus an input handler (no built-in two-way binding) |
| Shared state | injectable services provided through dependency injection | context (`createContext`), or signals and stores in modules |
| Styling | component-scoped styles through view encapsulation | CSS modules or any CSS approach; no built-in scoping |
| Routing and rendering | the built-in Angular Router | Solid Router, or SolidStart |
| Testing | Jasmine-style tests run through the Angular CLI (`ng test`) | Vitest with Solid Testing Library |
| Build | the Angular CLI (`ng`) | Vite with `vite-plugin-solid` |

## Method

1. **Choose the strategy.** For a small unit, convert it directly. For a large
   application, migrate incrementally: mount Solid components inside
   Angular pages (or the reverse), convert route by route or leaf component by
   leaf component, and retire Angular last.
2. **Inventory the source.** List components with their props, events, and
   slots or children; shared state; routes and data loading; global styles;
   and third-party libraries.
3. **Pin behavior first.** Run existing tests, and add component, end-to-end,
   or screenshot tests for anything untested. These define "done".
   See [[unit-testing]].
4. **Map dependencies.** For each Angular library, choose a Solid
   equivalent, a framework-neutral library, or a thin wrapper. Do not assume
   an equivalent exists; check maintenance and licensing.
5. **Map state and data flow.** Draw which component owns each piece of
   state, what is derived, and what is shared. Decide the Solid home for each
   (`createSignal` and `createStore`).
6. **Convert leaf components first.** Convert presentation components, then
   containers, then pages and routing. Keep each component's props, events,
   and markup contract stable.
7. **Re-express idioms.** Use Solid's own constructs for effects, form
   bindings, and shared state; do not simulate Angular patterns inside
   Solid.
8. **Check the difference hazards** (next section) and decide each one.
9. **Verify.** Compare behavior, keyboard and screen-reader use, rendered
   HTML, network calls, and visual output side by side. Measure bundle size,
   load time, and rendering performance.
10. **Clean up.** Remove adapters and the old framework from the build,
    update documentation and CI, and record intentional differences. See
    [[code-review-checklist]].

## Difference hazards

- **Reactivity.** Angular: change detection (zone.js-based by default), with signals as the newer reactive primitive and RxJS observables for asynchronous streams. Solid: signals: component functions run once, and only the expressions that read a signal re-run. Do not translate hook for hook or directive for directive; restate what depends on what, then use the target's update model. Components run once, so never destructure props or read signals outside a tracking scope, and call signals as functions.
- **Templates.** Angular: HTML templates with bindings (`[prop]`, `(event)`, `[(ngModel)]`) and control flow (`@if` and `@for` in recent versions; `*ngIf` and `*ngFor` in older ones). Solid: JSX compiled to direct DOM updates, with control flow through `<Show>`, `<For>`, and `<Switch>` components. Convert conditions, loops, and keys deliberately; keyed lists in particular must keep stable identity, or focus, scroll position, and input state will reset.
- **State.** Angular: component fields, signals, injectable services, RxJS, or NgRx for large applications. Solid: `createSignal` and `createStore`. Derived values: `computed` signals, pure pipes, or getters becomes `createMemo`, or plain functions that read signals. Keep one source of truth, and avoid copying derived data into separate state.
- **Effects and lifecycle.** Angular: `effect`, lifecycle hooks such as `ngOnInit` and `ngOnDestroy`, and RxJS subscriptions. Solid: `createEffect` (dependencies tracked automatically), `onMount`, and `onCleanup`. Check cleanup of timers, listeners, and subscriptions, and what runs on the server compared with the client.
- **Props, events, and children.** Props: `@Input()` or signal `input()` become a props object that must not be destructured, or reactivity is lost. Events: `@Output()` with `EventEmitter`, or `output()` become JSX handlers such as `onClick`. Children: content projection with `<ng-content>` become `props.children` and the `children` helper. Keep each component's public contract the same.
- **Forms and two-way binding.** Angular: `[(ngModel)]` (FormsModule) or reactive forms. Solid: a value plus an input handler (no built-in two-way binding). Check validation, focus handling, IME input, and when a field's value commits.
- **Sharing state.** Angular: injectable services provided through dependency injection. Solid: context (`createContext`), or signals and stores in modules. Map the scope and lifetime of each shared value, not only its API.
- **Styling.** Angular: component-scoped styles through view encapsulation. Solid: CSS modules or any CSS approach; no built-in scoping. Check selector specificity, scoping, and global styles after the move, and compare screenshots.
- **Routing and rendering.** Angular: the built-in Angular Router. Solid: Solid Router, or SolidStart. Decide server rendering, static generation, or client rendering explicitly, and check hydration, data loading, and SEO-relevant markup.
- **Accessibility.** Re-test keyboard navigation, focus order, labels, and live regions; conversions often drop attributes silently. See [[web-content-accessibility-guidelines]].

## Output format

Choose the shape that fits the request:

- **Converted component**: the Solid code in fenced blocks, with a short
  list of intentional differences.
- **Migration plan**: scope, strategy, component order, dependency mapping,
  state map, test plan, risks, and rollback plan.
- **Review of a conversion**: each hazard above as a row with "handled",
  "partly", or "missing", and a recommended fix.

```text
CONVERSION NOTES — Angular to Solid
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
  a Solid feature exists, say so and point to the official documentation.
- **Keep URLs, markup contracts, and data formats stable** unless a change is
  agreed.
- **Flag what cannot be verified**, such as performance or server behavior,
  instead of guessing.

## Self-check before answering

- Are the Angular and Solid versions stated or assumed?
- Does every hazard above have a decision?
- Is each library mapped to a real, checked Solid option or flagged?
- Is state ownership explicit, with no duplicated derived state?
- Do accessibility, routing, and rendering mode match the source?
- Are intentional differences listed?

## Common pitfalls

- **Transliterating syntax** while keeping Angular's mental model.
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

> Convert this Angular component into Solid. It shows a searchable list of
> items, lets the user delete an item, and loads the data from an API. Keep
> the same props and events, tell me which libraries to use in Solid, and
> list every place where the two frameworks behave differently.

## Learn more

- Angular: [https://angular.dev/](https://angular.dev/) for the official documentation.
- Solid: [https://www.solidjs.com/](https://www.solidjs.com/) for the official documentation.
- [[angular-programming]] for Angular.
- [[solid-programming]] for Solid.
- [[web-framework-from-solid-into-angular]] for the reverse direction.
- [[refactoring]] for restructuring within one framework.
- [[unit-testing]] for tests, and [[web-content-accessibility-guidelines]]
  for accessibility.
- [[code-review-checklist]] for reviewing the result.
