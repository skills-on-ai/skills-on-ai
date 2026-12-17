---
name: ui-framework-from-melt-ui-into-lily
description: Use when replacing Melt UI builders in Svelte, either the store-based `@melt-ui/svelte` (createDialog, use:melt) or the Svelte 5 `melt` package (class builders and spread attributes), with Lily Design System Svelte components, or reviewing such a conversion. Differs from [[ui-framework-from-bits-ui-into-lily]] (Bits UI components built on Melt ideas) and [[ui-framework-from-base-ui-into-lily]] (React); use [[lily-design-system-svelte]] for the target binding.
---

# UI Framework from Melt UI into Lily

Replace Melt UI builders with Lily Design System Svelte components while
keeping what people can do. Melt UI does not ship components. It ships
builders that return attributes, actions, and state, and the application
writes every element and every class. Lily ships whole headless
components on native elements. The conversion therefore moves markup
ownership: elements the application wrote by hand become Lily components,
and the application keeps only the content, labels, and styling.

Two generations exist. `@melt-ui/svelte` uses `createX()` functions that
return `elements`, `states`, `helpers`, and `options` as Svelte stores,
applied with `use:melt={$trigger}`. The `melt` package targets Svelte 5
with class builders such as `new Toggle()` from `melt/builders`, applied by
spreading `{...toggle.trigger}`, and optional components in
`melt/components`. Identify which one each file uses before changing it.

## Input required

- The Melt imports, the builders created, the elements they are spread on,
  and the styles and tests around them.
- The resolved `@melt-ui/svelte` or `melt` version, the Svelte version, and
  whether `@melt-ui/pp` is configured in `svelte.config.js`.
- The target `@lilydesignsystem/svelte-headless` version and its exports.
- Supported browsers, input methods, locales, and rendering mode,
  including SvelteKit server rendering.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions that change
the work, in one batch.

1. Which builders or journeys are in scope?
2. Is the project on Svelte 5 runes, or still on Svelte 4 stores?
3. Should the current appearance stay, or is a Lily theme part of the change?
4. Which `data-melt-*` selectors, store subscriptions, or form fields have outside consumers?
5. Which Melt behaviors (floating positioning, typeahead, date handling) must stay?

## Method

### 1. Find the real dependency boundary

Builders are often created in one module and shared through context or
props, so the element tree and the state can live in different files.
Adapt these read-only searches.

```sh
rg -n "@melt-ui/svelte|@melt-ui/pp|from ['\"]melt(/builders|/components)?['\"]"
rg -n 'create(Dialog|Popover|Tooltip|Select|Combobox|Menu|DropdownMenu|Tabs|Accordion|Collapsible|Toggle|Switch|Checkbox|RadioGroup|Toaster|Slider)\('
rg -n 'use:melt=|\{\.\.\.\$[a-z]+\}|\{\.\.\.[a-z]+\.(trigger|content|root|item|input)\}'
rg -n 'onOpenChange|onValueChange|onCheckedChange|forceVisible|portal:|positioning:|closeOnOutsideClick'
rg -n 'data-melt-|\[data-state|\[data-highlighted|\[data-disabled'
```

Record each builder's `states` that other code subscribes to, such as
`$open` or `$selected`, and every change function. Record `portal`,
`forceVisible`, and transition use, because Melt lets the application own
mounting and animation.

### 2. Capture an interaction before replacing it

Pick one journey and record it on the Melt build: accessible name, role,
state, focus sequence, submitted data, and result. Include cancellation,
a second opening, and an external state change such as a store write.
Melt's `open` and `value` options accept a writable store for controlled
state, and change functions such as `onOpenChange: ({ curr, next }) => next`
can veto or transform a change. In the `melt` package, props take a value
or a getter, and callbacks such as `onValueChange` write back. Note every
place where a change function returns something other than `next`.

Write the regression test at the user boundary, by role and name. Do not
query `data-melt-*` attributes; they disappear with the library.

### 3. Map builders to Lily components

Verify each name in the installed `@lilydesignsystem/svelte-headless`.

| Melt builder | Lily candidate | Notes |
| --- | --- | --- |
| Dialog | Dialog, AlertDialog | Native `dialog`; `bind:open`; no portal needed |
| Popover | Popover | Native popover attribute; trigger names it by `id` |
| Tooltip | Tooltip | `bind:visible`; caller wires hover, focus, and `aria-describedby` |
| LinkPreview | HoverCard | `bind:open` |
| DropdownMenu, ContextMenu, Menubar | DropdownMenu, ContextMenu, MenuBar | Items need `role="menuitem"` |
| Select | Select, Listbox, MultiSelect | Prefer native `select` for simple lists |
| Combobox | Combobox | `bind:value`, `bind:open`, `onSelect` |
| Tabs | TabBar, TabBarButton, TabPanel | Caller owns the selected tab |
| Accordion | AccordionList, AccordionListItem | `details` elements; check single versus multiple |
| Collapsible | Collapsible | `summary` string prop, `bind:open` |
| Toggle | ToggleButton | `bind:pressed` |
| ToggleGroup, Toolbar | ToggleGroup | Toolbar arrow-key navigation may need an adapter |
| Switch | SwitchButton | `bind:checked`; no form value |
| Checkbox | CheckboxInput | Native input, `bind:checked` |
| RadioGroup | RadioGroup, RadioInput | Native fieldset and radios |
| Slider | Slider | Native range input; multi-thumb is a gap |
| PinInput | PinInputDiv, OneTimePasswordInput | Check paste and autofill |
| TagsInput | TagInputDiv | `onadd` can return false to reject |
| Progress | Progress, ProgressBar | |
| Pagination | PaginationNav | Caller renders the links |
| Avatar | Avatar, AvatarImage, AvatarText | |
| Toaster | Toast, Sonner | Application keeps the queue and timers |
| TreeView | TreeList, TreeNav | |
| Calendar, DateField, DatePicker | DateInput, DateField, or `@lilydesignsystem/svelte-date-time-picker` | Melt uses `@internationalized/date` values |
| Label, Separator, ScrollArea | Label, Separator, ScrollArea | |

Classify each use as a direct component, a composition, a native element,
a local adapter, or a gap. Some builders, especially newer or uncommon
ones, may have no Lily counterpart; keep the builder for that element and record
the gap.

### 4. Translate stores, getters, and change functions

Lily Svelte components use Svelte 5 `$bindable` props. Replace a writable
store passed as `open` with a `$state` variable and `bind:open`. Replace
`$open` subscriptions in other components with the same state passed down,
or a shared `$state` module. Do not keep a store purely to feed a Lily
prop.

A Melt change function can refuse or transform a change before it
happens. A Lily binding writes the new value directly. Where the old code
vetoed, keep the rule in the caller: bind to a local value and use an
`$effect` or event handler to restore or adjust it, or control the
component without `bind:` and handle the native event yourself. Test an
owner that rejects the change and one that changes it externally.

For the `melt` package, replace getter props such as `value: () => value`
and `onValueChange: (v) => (value = v)` with `bind:value` or the Lily
equivalent. Melt components from `melt/components` already use
`bind:value`, so the call site changes less.

### 5. Hand element ownership to Lily

With Melt, the application wrote the `button`, `div`, or `input` and
spread builder attributes onto it. Lily components render their own
element. Move the visible content into the component's children or
`label`, and move classes onto the component through `class`. Remove the
old element, its `use:melt` action, and its spread attributes together;
leaving a spread on a wrapper creates duplicate roles or IDs.

Melt overlays often use `portal`, `forceVisible: true`, and Svelte
transitions on `{#if $open}`. Lily Dialog, Drawer, and Sheet render only
while open and use the top layer, so remove the portal and the `{#if}`.
Move enter and exit animation to CSS on the `dialog` element, keeping
`prefers-reduced-motion`. Melt's floating positioning (`positioning:
{ placement }`) has no Lily equivalent; position popovers in CSS or keep
a small local adapter.

### 6. Work through a toggle

This source uses the Svelte 5 `melt` builder.

```svelte
<script lang="ts">
  import { Toggle } from "melt/builders"

  let bold = $state(false)
  const toggle = new Toggle({
    value: () => bold,
    onValueChange: (v) => (bold = v),
  })
</script>

<button {...toggle.trigger} class="tool" aria-label="Bold">B</button>
```

The store-based `@melt-ui/svelte` version of the same control used
`createToggle` and `<button use:melt={$root}>`. Check the element name
the installed version returns.

The Lily version renders the `button` itself, with `type="button"` and
`aria-pressed`, and toggles on click and Space.

```svelte
<script lang="ts">
  import { ToggleButton } from "@lilydesignsystem/svelte-headless"

  let bold = $state(false)
</script>

<ToggleButton class="tool" label="Bold" bind:pressed={bold}>B</ToggleButton>
```

Lily ToggleButton sets `aria-label` from `label`, so the visible text is
not the accessible name. Keep the label's words consistent with what is
shown, for voice control users. Styles that targeted the
builder's state attribute (check the rendered DOM, such as `data-state`)
move to `.toggle-button[aria-pressed="true"]`. Run the same test on both builds:
Tab to the button, press Space twice, click once, and confirm `bold` and
`aria-pressed` agree after each step.

### 7. Keep form submission equal

Several Melt builders expose a hidden input element and a `name` option so
the form sees the value; others submit nothing unless the application
adds an input. Compare `FormData` before and after. Lily CheckboxInput,
RadioInput, Select, Slider, and NumberInput are native controls and submit
normally. Lily SwitchButton and ToggleButton are buttons; add a hidden
input when the server reads their state. For Melt date builders, convert
`@internationalized/date` values to the string format the server expects
and test time zones and locales.

### 8. Transfer styling without changing semantics

Melt styling is usually Tailwind or scoped CSS on elements the
application owned, with selectors on `data-state`, `data-highlighted`,
`data-disabled`, `data-melt-*`, or Tailwind `data-[state=open]:`
variants. List those selectors and rewrite them against Lily class hooks
(`.dialog`, `.collapsible`, `.toggle-button`) and ARIA or native state
(`[aria-pressed="true"]`, `[aria-checked="true"]`, `[open]`). Scoped
`<style>` rules no longer reach the element once Lily renders it; use
`class` with `:global()` carefully, a shared stylesheet, or a theme from
`@lilydesignsystem/themes`. Test forced colors, reduced motion, 200% zoom,
and long translated labels.

### 9. Verify and retire the old dependency

Run `svelte-check`, unit tests, and browser tests after each slice. Check
server rendering and hydration in SvelteKit. Search again for
`@melt-ui/`, `melt/builders`, `use:melt`, `data-melt-`, and `createX`
calls. Remove `@melt-ui/pp` from `svelte.config.js` when no file needs it.
When the last consumer is gone, update the manifest and lockfile with the
existing package manager and check the clean build.

## Output format

For an implementation, deliver the change and summarize verification. For
a plan, order slices by dependency and risk. For a review, report the
highest-impact behavior gaps first. Use one entry per interaction.

```text
Interaction / entry point
Melt generation, builder, options, and change functions
Lily component, native element, or adapter
State owner, store or getter replaced, and element ownership moved
Form payload, keyboard, and failure checks before and after
Styling selectors moved, intentional differences, and rollback
```

## Ground rules

- Keep Svelte; this is a component-library change.
- Use Lily props verified in the installed Svelte binding.
- Keep labels, business rules, and writes under application control.
- Preserve every veto or transform a change function performed.
- Label adapters and report untested cases explicitly.

## Self-check before answering

- Was each builder's old element removed with its spread or action?
- Does any store remain only to feed a Lily prop?
- Are vetoes from change functions still enforced?
- Do both builds submit the same `FormData`?
- Do styles still match now that Lily owns the element?
- Which Melt packages and preprocessor settings remain, and why?

## Common pitfalls

- Mixing the two Melt generations' APIs when reading old code.
- Leaving `use:melt` or builder spreads on a wrapper around a Lily component.
- Losing a veto because `bind:` writes the value directly.
- Keeping `portal` and `forceVisible` around a native `dialog`.
- Scoped Svelte styles that no longer reach Lily-rendered elements.
- Treating ToggleButton's `label` as optional when the visible text is an icon.

## Example prompt

> Our SvelteKit admin uses @melt-ui/svelte for dialogs, a select, and
> toggles. Replace them with Lily Svelte headless components, keep the
> current Tailwind look, keep form payloads the same, and tell us which
> builders have no Lily equivalent.

## Learn more

- [Melt UI](https://melt-ui.com/) documents the store-based builders, `use:melt`, and change functions.
- [Melt next](https://next.melt-ui.com/) documents the `melt` package builders and components for Svelte 5.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog. Check examples against the installed package.
- [[lily-design-system-svelte]] and [[svelte-programming]] cover the target binding and Svelte 5.
- [[ui-framework-from-bits-ui-into-lily]] and [[ui-framework-from-ark-ui-into-lily]] cover related sources.
- [[accessibility-testing]], [[screen-reader-testing]], and [[visual-testing]] cover complementary checks.
