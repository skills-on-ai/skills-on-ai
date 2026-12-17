---
name: ui-framework-from-bits-ui-into-lily
description: Use when replacing Bits UI components in Svelte 5 (bits-ui, often under shadcn-svelte) with Lily Design System Svelte components, or reviewing such a conversion for behavior, forms, accessibility, and styling. Differs from [[ui-framework-from-melt-ui-into-lily]] (builders rather than components) and [[ui-framework-from-shadcn-ui-into-lily]] (copy-in component wrappers); use [[lily-design-system-svelte]] for the target binding.
---

# UI Framework from Bits UI into Lily

Replace Bits UI compound components with Lily Design System Svelte
components while keeping what people can do. Bits UI renders parts such
as `Dialog.Root`, `Dialog.Trigger`, `Dialog.Content`, and `Dialog.Close`,
manages focus, dismissal, scroll lock, and floating positioning in
JavaScript, and lets the application replace any part's element through a
`child` snippet. Lily renders one headless component per pattern on
native elements such as `dialog`, `details`, `select`, and the popover
attribute. The work is to decide which Bits behaviors the application
relies on and where each one lives afterwards.

Many projects use Bits through shadcn-svelte, which copies styled
wrappers into `src/lib/components/ui`. Convert those wrappers and their
callers together. For an implementation request, change the code and run
the checks. For a plan or review, use the same method to find decisions
and missing evidence.

## Input required

- The Bits imports, local wrappers (including shadcn-svelte files),
  consumers, styles, and tests.
- The resolved `bits-ui` and Svelte versions, and any `svelte-sonner`,
  `@internationalized/date`, `tailwind-variants`, or `tailwind-merge` use.
- The target `@lilydesignsystem/svelte-headless` version and its exports.
- Supported browsers, input methods, locales, and SvelteKit rendering mode.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions that change
the work, in one batch.

1. Which components or journeys are in scope?
2. Are the shadcn-svelte wrappers kept as the public API, or replaced at call sites?
3. Should the current appearance stay, or is a Lily theme part of the change?
4. Which props, `data-*` selectors, callbacks, or form fields have outside consumers?
5. Which Bits behaviors (typeahead, floating placement, date handling) must stay?

## Method

### 1. Find the real dependency boundary

Start with manifests, lockfiles, imports, and re-exports. shadcn-svelte
wrappers re-export Bits parts under local names, so a component called
`Button` or `Select` may be Bits underneath. Adapt these read-only searches.

```sh
rg -n "from ['\"]bits-ui['\"]|svelte-sonner|@internationalized/date|components\.json"
rg -n '\.(Root|Trigger|Portal|Overlay|Content|Item|Viewport|Thumb|Close)\b' src
rg -n 'child\(|\{#snippet child|forceMount|BitsConfig|onOpenChange|onValueChange|onCheckedChange'
rg -n 'onInteractOutside|onEscapeKeydown|escapeKeydownBehavior|interactOutsideBehavior|onCloseAutoFocus'
rg -n 'data-(state|highlighted|disabled|selected)|\[data-[a-z-]+-(root|content|item|trigger)\]|data-\[state='
```

Treat matches as leads and check each import. Record any `BitsConfig`
(default portal target and locale), shared `Portal`, or `Toaster` from
`svelte-sonner` mounted in a layout.

### 2. Capture an interaction before replacing it

Pick one journey and record it on the Bits build: accessible name, role,
state, focus sequence, submitted data, and result. Include cancellation,
a second opening, and outside clicks. Bits callbacks such as
`onInteractOutside` and `onEscapeKeydown` receive an event that the
caller can `preventDefault()` to keep a layer open; `onOpenAutoFocus` and
`onCloseAutoFocus` redirect focus. Record every such override, because
Lily has no equivalent hooks and the rule must move to the caller.

Write the regression test at the user boundary, by role and name. Do not
query Bits data attributes; they disappear with the library.

### 3. Map Bits components to Lily components

Verify each name in the installed `@lilydesignsystem/svelte-headless`.

| Bits UI | Lily candidate | Notes |
| --- | --- | --- |
| Button | Button | `disabledFocusable` exists for a focusable disabled state |
| Dialog | Dialog | Native `dialog`, `bind:open`, `initialFocus`, `returnFocus` |
| AlertDialog | AlertDialog | `title` and `description` props name and describe it |
| Popover | Popover | Native popover attribute; trigger names it by `id` |
| Tooltip | Tooltip | `bind:visible`; caller wires hover, focus, and `aria-describedby` |
| LinkPreview | HoverCard | `bind:open` |
| DropdownMenu, ContextMenu, Menubar | DropdownMenu, ContextMenu, MenuBar | Items need `role="menuitem"` |
| Select | Select, Listbox, MultiSelect | Native `select` for simple lists |
| Combobox | Combobox | Caller filters options; `onSelect` gets the value |
| Command | Command | Search region with a listbox |
| Tabs | TabBar, TabBarButton, TabPanel | Caller owns the selected tab |
| Accordion | AccordionList, AccordionListItem | `details`; check single versus multiple |
| Collapsible | Collapsible | `summary` string prop, `bind:open` |
| Checkbox | CheckboxInput | Native input; check indeterminate |
| RadioGroup | RadioGroup, RadioInput | Native fieldset and radios |
| Switch | SwitchButton | Button with `role="switch"`; no hidden input |
| Toggle, ToggleGroup, Toolbar | ToggleButton, ToggleGroup | Toolbar arrow keys may need an adapter |
| Slider | Slider | Native range input; multiple thumbs is a gap |
| PinInput | PinInputDiv, OneTimePasswordInput | Check paste and autofill |
| RatingGroup | FiveStarRatingRadioGroup | Partial match |
| Progress, Meter | Progress, ProgressBar, Meter | |
| Pagination | PaginationNav | Caller renders the links |
| Avatar | Avatar, AvatarImage, AvatarText | |
| Label, Separator, ScrollArea | Label, Separator, ScrollArea | |
| NavigationMenu | NavigationMenu | Compare hover and keyboard behavior |
| Calendar, DateField, DatePicker, TimeField | DateInput, DateField, TimeInput, or `@lilydesignsystem/svelte-date-time-picker` | Bits uses `@internationalized/date` values |
| `svelte-sonner` Toaster | Sonner, Toast | Application keeps the queue and timers |

Classify each use as a direct component, a composition, a native element,
a local adapter, or a gap. Keep the Bits part for a gap until its
replacement is tested.

### 4. Translate bindings and callbacks

Bits and Lily both use Svelte 5 bindings, so `bind:open`, `bind:value`,
and `bind:checked` often carry over by name. Check each target prop: Lily
Tooltip uses `visible`, ToggleButton uses `pressed`, and Collapsible
takes the summary as a string. Bits function bindings
(`bind:open={getOpen, setOpen}`) that validate or transform a change
become a plain `$state` plus caller logic, because Lily writes the bound
value directly.

`onOpenChange` and `onValueChange` callbacks that only mirror state can
go. Callbacks with side effects, such as saving or analytics, move to an
`$effect` on the bound value or to the native event the Lily element
fires. `onOpenChangeComplete` timing tied to an exit animation needs a
CSS `transitionend` listener or a deliberate simplification.

Bits Select and Combobox take `type="single"` or `type="multiple"` and an
`items` array for typeahead and labels. Lily Select is a native
`select`, which brings platform typeahead; use MultiSelect or Listbox for
multiple values. Test two options with identical labels and a disabled
option.

### 5. Replace child snippets and portals

A `{#snippet child({ props })}` block spreads Bits attributes and handlers
onto an element the application chose. Trace each one to the element that
receives focus. Lily components render their own element, so pass content
as children and classes through `class`. Never wrap a Lily Button inside a
Bits trigger, or the reverse, which creates two activation targets.

Remove `Dialog.Portal`, `Dialog.Overlay`, and `forceMount` around a Lily
Dialog, Drawer, or Sheet; they use the top layer and `::backdrop`. Bits
floating content (`side`, `align`, `sideOffset`, collision avoidance)
has no Lily equivalent; position the Lily Popover in CSS, accept the
default, or keep a local adapter. Bits dialogs close on outside click by
default; Lily Dialog keeps the dialog open unless `closeOnBackdrop` is set.

### 6. Work through a switch in a form

This source uses Bits UI in a settings form posted to a SvelteKit action.

```svelte
<script lang="ts">
  import { Label, Switch } from "bits-ui"

  let marketing = $state(false)
</script>

<form method="POST">
  <Switch.Root id="marketing" name="marketing" bind:checked={marketing}>
    <Switch.Thumb />
  </Switch.Root>
  <Label.Root for="marketing">Marketing emails</Label.Root>
  <button>Save</button>
</form>
```

Bits renders a hidden input when `name` is set, so the action receives
`marketing` when the switch is on. Lily SwitchButton is a `button` with
`role="switch"` and no `name`, so the form must carry the value itself.

```svelte
<script lang="ts">
  import { Button, SwitchButton } from "@lilydesignsystem/svelte-headless"

  let marketing = $state(false)
</script>

<form method="POST">
  <SwitchButton id="marketing" label="Marketing emails" bind:checked={marketing} />
  <label for="marketing">Marketing emails</label>
  {#if marketing}
    <input type="hidden" name="marketing" value="on" />
  {/if}
  <Button type="submit">Save</Button>
</form>
```

Check the submitted value the server expects; Bits documents its own
default, so compare `FormData` from both builds rather than assuming
`"on"`. The `label` prop sets `aria-label`, which overrides the visible
label, so keep the words identical. Styles on
`[data-switch-root][data-state="checked"]` (confirm in the rendered DOM)
move to `.switch-button[aria-checked="true"]`, and the thumb becomes a
pseudo-element because SwitchButton renders no child part. Test Tab,
Space, click on the label, submit with Enter from another field, and
reset.

### 7. Keep form payloads equal

Bits Checkbox, RadioGroup, Select, Slider, and Switch can render hidden
inputs from `name`. Lily CheckboxInput, RadioInput, Select, Slider, and
NumberInput are native controls and submit normally. Lily SwitchButton,
ToggleButton, and Combobox need a hidden input where the server reads
their value. Convert `@internationalized/date` values to the string the
server expects. Move error and description text into Lily Field
(`label`, `description`, `error`, `required`) and spread its `id`,
`describedBy`, and `invalid` onto the control. Compare `FormData`,
SvelteKit action results, and progressive enhancement with JavaScript off.

### 8. Transfer styling without changing semantics

Bits is unstyled. Styling usually comes from shadcn-svelte Tailwind
classes, `tailwind-variants` recipes, and variants such as
`data-[state=open]:animate-in` or `data-highlighted:bg-accent`. List each
state selector and rewrite it against Lily class hooks (`.dialog`,
`.switch-button`, `.select`) and ARIA or native state (`[aria-checked]`,
`[aria-expanded]`, `[open]`, `:checked`). Tailwind classes passed through
`class` still work on Lily components; selectors on Bits attributes do not.

To adopt a Lily theme, load a stylesheet from `@lilydesignsystem/themes`.
shadcn-svelte CSS variables such as `--primary` and `--background` map onto
Lily custom properties such as `--color-primary` and `--color-base-100`;
map them once in a theme layer. Test forced colors, reduced motion, 200%
zoom, dark mode, and long translated labels.

### 9. Verify and retire the old dependency

Run `svelte-check`, unit tests, and browser tests after each slice. Check
server rendering, hydration, and form actions. Search again for
`bits-ui`, `svelte-sonner`, `BitsConfig`, child snippets, and Bits data
selectors. Delete shadcn-svelte wrapper files and `components.json` only
when nothing imports them. When the last consumer is gone, update the
manifest and lockfile with the existing package manager and check the
clean build.

## Output format

For an implementation, deliver the change and summarize verification. For
a plan, order slices by dependency and risk. For a review, report the
highest-impact behavior gaps first. Use one entry per interaction.

```text
Interaction / entry point
Bits component, parts, callbacks, and wrapper layer
Lily component, native element, or adapter
Binding and callback translation, element ownership
Form payload, keyboard, and failure checks before and after
Styling selectors moved, intentional differences, and rollback
```

## Ground rules

- Keep Svelte and SvelteKit; this is a component-library change.
- Use Lily props verified in the installed Svelte binding.
- Keep labels, business rules, and writes under application control.
- Move every `preventDefault` override and focus redirect to the caller.
- Label adapters and report untested cases explicitly.

## Self-check before answering

- Does each trigger render one interactive element and one action?
- Were outside-click and Escape overrides preserved or deliberately dropped?
- Do both builds submit the same `FormData` and action result?
- Were portals, overlays, and `forceMount` removed around native dialogs?
- Do Tailwind state variants still match the new DOM?
- Which Bits imports and shadcn-svelte wrappers remain, and why?

## Common pitfalls

- Assuming Lily SwitchButton submits a value like Bits' hidden input.
- Keeping `data-[state=...]` variants that no longer match anything.
- Losing an `onInteractOutside` veto that protected unsaved work.
- Passing the visible label only, while `aria-label` from `label` says something else.
- Removing `svelte-sonner` before every `toast()` call has a replacement.
- Converting `@internationalized/date` values without testing time zones.

## Example prompt

> Our SvelteKit app uses shadcn-svelte on top of Bits UI. Replace the
> dialog, select, switch, and tooltip with Lily Svelte headless
> components, keep the Tailwind look, keep the form actions unchanged, and
> list anything Bits did that Lily does not.

## Learn more

- [Bits UI](https://bits-ui.com/) documents components, the child snippet, and state management.
- [shadcn-svelte](https://www.shadcn-svelte.com/) documents the copied wrapper layer.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog. Check examples against the installed package.
- [[lily-design-system-svelte]] and [[svelte-programming]] cover the target binding and Svelte 5.
- [[ui-framework-from-melt-ui-into-lily]] and [[ui-framework-from-shadcn-ui-into-lily]] cover related sources.
- [[accessibility-testing]], [[screen-reader-testing]], and [[visual-testing]] cover complementary checks.
