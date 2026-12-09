---
name: alpine-programming
description: Use when asked to write, explain, or debug general-purpose Alpine.js code — x-data, x-show, x-if, x-for, x-bind, x-on, x-model, stores, reusable components — to add small amounts of interactivity to server-rendered HTML without a build step. Distinct from [[vue-programming]] (a full component framework with similar directive ideas), [[nunjucks-programming]] (a server-side template engine with no client behavior), and [[web-framework-from-vue-into-alpine]] (converting an application between frameworks).
---

# Alpine Programming

Covers Alpine.js: a small library that adds behavior to HTML you already
have, using `x-` attributes. It suits server-rendered pages, where the
server or a template engine such as [[nunjucks-programming]] produces the
markup and Alpine handles dropdowns, tabs, modals, and small forms. There
are no component files and no build step is required, which also means
no component tree, typed props, or slots. Its directive style is similar to
[[vue-programming]]. Confirm the version in use.

## Loading

```html
<script defer src="https://cdn.jsdelivr.net/npm/alpinejs@3.x.x/dist/cdn.min.js"></script>
```

Alpine can also be installed from npm and started with `Alpine.start()`.

## State and visibility: x-data, x-show

```html
<div x-data="{ open: false }">
  <button @click="open = !open">Toggle</button>
  <div x-show="open" x-transition>Hello</div>
</div>
```

`x-data` declares reactive state for the element and its children. `x-show`
toggles CSS `display`; the element stays in the DOM. `@click` is shorthand
for `x-on:click`, and `:attr` is shorthand for `x-bind:attr`.

## Conditions and loops: x-if, x-for

```html
<div x-data="{ items: ['a', 'b'] }">
  <template x-if="items.length === 0">
    <p>No items</p>
  </template>
  <template x-for="item in items" :key="item">
    <li x-text="item"></li>
  </template>
</div>
```

`x-if` and `x-for` must be on a `<template>` element with a **single root
child**. `x-if` adds and removes the element, unlike `x-show`. Give `x-for`
a `:key` when items can reorder.

## Forms: x-model

```html
<div x-data="{ name: '' }">
  <input type="text" x-model="name">
  <p>Hello, <span x-text="name"></span></p>
</div>
```

`x-model` binds an input two-way. Modifiers such as `.lazy`, `.number`, and
`.debounce` adjust when and how the value updates.

## Reusable components and global state

```html
<script>
  document.addEventListener('alpine:init', () => {
    Alpine.data('dropdown', () => ({
      open: false,
      toggle() { this.open = !this.open },
    }))
    Alpine.store('theme', { dark: false })
  })
</script>

<div x-data="dropdown">
  <button @click="toggle">Menu</button>
  <ul x-show="open">...</ul>
</div>
<body :class="$store.theme.dark && 'dark'">
```

`Alpine.data` names a reusable state-and-methods object. `Alpine.store` holds
global state, read with `$store`. Nested `x-data` scopes inherit from their
ancestors.

## Effects, init, and events

`x-init` runs code when an element initializes, `x-effect` re-runs when the
reactive values it reads change, and `$watch` observes one value. Components
talk to each other with `$dispatch('name', detail)` and listen with
`@name.window`. Magic properties such as `$refs`, `$el`, and `$nextTick` give
access to the DOM.

## Common pitfalls

- **Putting `x-if` or `x-for` on a normal element** — they need a
  `<template>`, with exactly one root element inside.
- **Using `x-show` when the content must not exist** — it only hides.
- **Large inline expressions** — move logic into `Alpine.data`.
- **Flash of unstyled content** — hide elements until Alpine starts with
  `x-cloak` and a `[x-cloak] { display: none }` rule.
- **Writing untrusted server data into attributes** — escape it, since
  `x-data` and other attributes are evaluated as JavaScript.
- **Treating Alpine as a full framework** — large state, routing, and
  component reuse across many pages call for a different tool.
- **Missing `defer` on the script tag** — Alpine may start before the DOM
  is ready.
- **Content security policy errors** — the standard build evaluates
  expressions and needs a CSP-compatible build if `unsafe-eval` is blocked.

## Learn more

- [Alpine.js documentation](https://alpinejs.dev/)
- [[vue-programming]] for a component framework with similar directives.
- [[nunjucks-programming]] for server-side templating.
- [[web-framework-from-vue-into-alpine]] and
  [[web-framework-from-nunjucks-into-alpine]] for converting between
  frameworks.
