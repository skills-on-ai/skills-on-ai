---
name: ui-framework-from-skeleton-into-lily
description: Use when replacing Skeleton (`@skeletonlabs/skeleton` Tailwind presets and themes, plus `@skeletonlabs/skeleton-svelte` or `@skeletonlabs/skeleton-react` Zag.js components, or the older Svelte-only v2 stores and AppShell) with Lily Design System, or reviewing such a conversion. Differs from [[ui-framework-from-ark-ui-into-lily]] (unstyled Zag.js components) and [[ui-framework-from-daisyui-into-lily]] (Tailwind classes only); use [[lily-design-system-svelte]] or [[lily-design-system-react]] for the target binding.
---

# UI Framework from Skeleton into Lily

Replace Skeleton with Lily Design System while keeping what people can do
and, where asked, how the interface looks. Skeleton has two layers. Its
core package, `@skeletonlabs/skeleton`, is a Tailwind plugin of CSS
classes (`btn`, `card`, `badge`, `chip`, `input`), presets such as
`preset-filled-primary-500`, design tokens, and themes selected with
`data-theme`. Its framework packages ship interactive components for
Svelte and React built on Zag.js, with an anatomy such as `Dialog`,
`Dialog.Trigger`, `Dialog.Positioner`, and `Dialog.Content`. Lily ships
headless components and separate theme stylesheets with no utility
classes. Convert behavior and appearance as separate, testable steps.

Skeleton's API changed substantially between major versions. Version 2
was Svelte only, with `AppShell`, `AppRail`, `initializeStores()`,
`getModalStore()`, `getToastStore()`, the `popup` action, and
`variant-filled-*` classes. Later versions moved to Tailwind 4, presets,
and Zag.js components for Svelte and React. Identify the installed major
version before reading any example.

## Input required

- The Skeleton imports, Tailwind classes, theme files, layout shell,
  consumers, and tests.
- The resolved `@skeletonlabs/*` versions, the Tailwind version, and the
  CSS entry file with its `@import` or plugin lines.
- The host framework and target Lily package, `@lilydesignsystem/svelte-headless`
  or `@lilydesignsystem/react-headless`, plus `@lilydesignsystem/themes` if
  adopting a Lily look.
- Supported browsers, input methods, locales, dark mode, and rendering mode.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions that change
the work, in one batch.

1. Which components, pages, or journeys are in scope, and which Skeleton major version?
2. Should the Skeleton look stay through Tailwind, or move to a Lily theme?
3. Will Tailwind remain in the project after the change?
4. Which props, classes, store APIs, or form fields have outside consumers?
5. Is the custom Skeleton theme or dark mode switch part of the change?

## Method

### 1. Find the real dependency boundary

Skeleton appears in three forms: component imports, utility classes in
markup, and theme CSS. Search all three. Adapt these read-only searches.

```sh
rg -n '@skeletonlabs/(skeleton|skeleton-svelte|skeleton-react|tw-plugin)|data-theme='
rg -n 'initializeStores|getModalStore|getToastStore|getDrawerStore|storePopup|use:popup|AppShell|AppRail|AppBar|LightSwitch'
rg -n 'onOpenChange|onValueChange|onCheckedChange|HiddenInput|Positioner|createToaster|element='
rg -n '\b(btn|btn-icon|card|chip|badge|input|select|textarea|label|table|placeholder)\b' src
rg -n '(preset|variant)-(filled|tonal|outlined|soft|ghost|glass)|(bg|text|border)-(primary|secondary|tertiary|success|warning|error|surface)-'
```

Treat matches as leads; words such as `card` and `label` appear in
ordinary code. Check the import or the CSS entry behind each class.
Record the layout shell, store initialization, toaster or modal
registries, and the dark mode mechanism, because they sit outside the
visible component.

### 2. Capture an interaction before replacing it

Pick one journey and record it on the Skeleton build: accessible name,
role, state, focus sequence, submitted data, and result. Include
cancellation, a second opening, dark mode, and a narrow screen. Take
screenshots of resting, hover, focus, and error states with the current
theme.

Skeleton framework components follow Zag.js: `open` plus
`onOpenChange(details)`, `checked` plus `onCheckedChange(details)`, and
form parts such as `Switch.HiddenInput`. Version 2 used stores and
component events instead. Log which values callers read and whether any
caller rejects a change. Write the regression test by role and name, not
by Skeleton class.

### 3. Map Skeleton components and classes to Lily

Verify each name in the installed Lily binding.

| Skeleton | Lily candidate | Notes |
| --- | --- | --- |
| `btn`, `btn-icon` | Button | Icon-only needs `label` |
| `btn-group` | ToggleGroup, or a `div` with buttons | Choose by semantics |
| `card` | Card | `heading`, `href`, `wholeCardLink` |
| `badge`, `chip` | Badge, Tag, ToggleButton | A clickable chip is a button |
| `input`, `select`, `textarea`, `label` | TextInput, Select, TextAreaInput, Field | Field links label, description, and error |
| `checkbox`, `radio` classes | CheckboxInput, RadioGroup, RadioInput | |
| `table` | Table, DataTable | |
| `placeholder` (loading) | Skeleton | |
| Dialog, v2 Modal | Dialog, AlertDialog | Native `dialog`; no modal registry |
| v2 Drawer | Drawer, Sheet | `side` prop |
| Popover, v2 `popup` action | Popover, DropdownMenu | Native popover attribute |
| Tooltip | Tooltip | Caller wires hover, focus, and `aria-describedby` |
| Menu | DropdownMenu, Menu | |
| Accordion | AccordionList, AccordionListItem | `details` elements |
| Collapsible | Collapsible | |
| Tabs | TabBar, TabBarButton, TabPanel | |
| Switch, v2 SlideToggle | SwitchButton | Button with `role="switch"`; no hidden input |
| Segment, v2 RadioGroup | SegmentGroup, RadioGroup | |
| Slider, v2 RangeSlider | Slider | Multiple thumbs is a gap |
| Combobox, Listbox, v2 Autocomplete | Combobox, Listbox | |
| TagsInput, v2 InputChip | TagInputDiv | |
| FileUpload, v2 FileDropzone | FileUpload | |
| Progress, ProgressRing | ProgressBar, ProgressCircle, Progress | |
| RatingGroup, v2 Ratings | FiveStarRatingRadioGroup | Partial match |
| Steps, v2 Stepper | StepList, StepListItem | |
| Pagination, v2 Paginator | PaginationNav | |
| Avatar | Avatar, AvatarImage, AvatarText | |
| TreeView | TreeList, TreeNav | |
| Toast, Toaster | Toast, Sonner | Application keeps queue and timers |
| DatePicker | DateInput, or `@lilydesignsystem/svelte-date-time-picker` | |
| AppBar, AppShell, v2 AppRail | Header, GrailLayout, RailNav | Check landmarks |
| v2 LightSwitch | ThemeSelect, or a Lily theme picker package | |
| Marquee, Carousel | Carousel, or a native element | Marquee is a gap; check reduced motion |

Classify each use as a direct component, a composition, a native element,
a local adapter, or a gap.

### 4. Translate state, stores, and anatomy

For Svelte, replace `{open}` plus `onOpenChange={(d) => (open = d.open)}`
with `bind:open`, and `checked` plus `onCheckedChange` with
`bind:checked`. For React, use `open` plus `onChange` where the Lily
component exposes it; read the component first. Callbacks that do more
than mirror state stay in the caller.

Version 2 stores need more work. A `getModalStore().trigger({ type:
"confirm", response })` call becomes local `$state` for `open` and an
explicit handler for each action button. A `getToastStore()` queue becomes
application state rendered into Lily Toast or Sonner, with timers the
application owns. Remove `initializeStores()` and the `<Modal />`,
`<Toast />`, and `<Drawer />` singletons from the root layout only after
the last trigger is gone.

Skeleton anatomy parts (`Positioner`, `Backdrop`, `Control`, `Thumb`,
`HiddenInput`) and the `element` render override have no Lily
counterpart. Lily renders its own element; pass content as children and
classes through `class`.

### 5. Work through a confirmation dialog

This Svelte source uses Skeleton's Zag.js Dialog with Tailwind presets.

```svelte
<script lang="ts">
  import { Dialog, Portal } from "@skeletonlabs/skeleton-svelte"

  let { onDelete }: { onDelete: () => void } = $props()
  let open = $state(false)
</script>

<Dialog {open} onOpenChange={(d) => (open = d.open)}>
  <Dialog.Trigger class="btn preset-filled-error-500">Delete</Dialog.Trigger>
  <Portal>
    <Dialog.Backdrop class="fixed inset-0 bg-surface-50-950/50" />
    <Dialog.Positioner class="fixed inset-0 flex items-center justify-center">
      <Dialog.Content class="card bg-surface-100-900 p-4 space-y-4">
        <Dialog.Title class="text-lg font-bold">Delete file?</Dialog.Title>
        <Dialog.Description>This cannot be undone.</Dialog.Description>
        <Dialog.CloseTrigger class="btn preset-tonal">Cancel</Dialog.CloseTrigger>
        <button type="button" class="btn preset-filled-error-500"
          onclick={() => { onDelete(); open = false }}>Delete</button>
      </Dialog.Content>
    </Dialog.Positioner>
  </Portal>
</Dialog>
```

A destructive confirmation fits Lily AlertDialog, which renders a modal
`dialog` with `role="alertdialog"`, names it from `title`, describes it
from `description`, and renders actions from its children. The trigger is
a Lily Button.

```svelte
<script lang="ts">
  import { AlertDialog, Button } from "@lilydesignsystem/svelte-headless"

  let { onDelete }: { onDelete: () => void } = $props()
  let open = $state(false)
</script>

<Button onclick={() => (open = true)}>Delete</Button>
<AlertDialog bind:open title="Delete file?" description="This cannot be undone."
  headingLevel={2}>
  <Button onclick={() => (open = false)}>Cancel</Button>
  <Button onclick={() => { onDelete(); open = false }}>Delete</Button>
</AlertDialog>
```

The `Portal`, `Backdrop`, and `Positioner` are gone: the top layer, the
`::backdrop` pseudo-element, and CSS centering replace them. Skeleton's
Zag dialog closed on an outside click; Lily AlertDialog closes on Escape
but not on a backdrop click. Confirm that difference is wanted. If
Tailwind stays, the classes can move onto the Lily components
(`class="btn preset-filled-error-500"` on Button, `class="card ..."` on
AlertDialog). If a Lily theme replaces Skeleton, drop them and style
`.alert-dialog` and `.button` through the theme. Test keyboard opening,
Tab containment, Escape, focus return to Delete, and a single call to
`onDelete`.

### 6. Keep form payloads equal

Skeleton framework form components render a hidden input part, and its
Tailwind form classes style native controls that already submit. Lily
CheckboxInput, RadioInput, Select, Slider, and TextInput are native and
submit normally. Lily SwitchButton and ToggleButton are buttons; add a
hidden input with the same name and value when the server reads them.
Move error and helper text into Lily Field `error` and `description`.
Compare `FormData` from both builds, including unchecked, cleared, and
reset states.

### 7. Transfer styling: presets, tokens, and themes

Decide first whether Tailwind and Skeleton's core CSS stay for a while.
Keeping them lets behavior move first, with `btn`, `card`, and preset
classes passed through `class`, and visual change later.

To adopt Lily's appearance, load a theme from `@lilydesignsystem/themes`
and remove the Skeleton theme import and `data-theme` value it set.
Skeleton tokens use numbered shades (`--color-primary-500`,
`--color-surface-100`) and paired light and dark utilities such as
`bg-surface-100-900`; Lily themes use role tokens such as
`--color-primary`, `--color-primary-content`, `--color-base-100`, and
`--color-base-content`. Map each Skeleton role to a Lily role once, in a
theme layer, rather than per component. Check that the chosen Lily theme
meets the contrast the Skeleton theme met, and that dark mode comes from
the theme rather than Tailwind `dark:` classes on each element.

Replace preset classes on state with selectors on Lily semantics, such as
`.switch-button[aria-checked="true"]` or `.toggle-button[aria-pressed="true"]`.
Test forced colors, reduced motion, 200% zoom, and long translated labels.

### 8. Verify and retire the old dependency

Run type checks, unit tests, and browser tests after each slice. Check
server rendering and hydration. Search again for `@skeletonlabs/`,
preset and variant classes, store helpers, and `data-theme` values from
Skeleton. Remove Skeleton's CSS imports, then the Tailwind plugin or
packages, only when no markup uses their classes; measure the compiled
CSS. When the last consumer is gone, update the manifest and lockfile with
the existing package manager and check the clean build.

## Output format

For an implementation, deliver the change and summarize verification. For
a plan, order slices by dependency and risk, separating behavior from
appearance. For a review, report the highest-impact gaps first. Use one
entry per interaction.

```text
Interaction / entry point
Skeleton version, component or classes, stores, and tokens relied on
Lily binding and component, native element, or adapter
State owner, store replaced, and callback translation
Form payload, keyboard, and failure checks before and after
Styling decision (keep Tailwind, map tokens, or Lily theme), differences, and rollback
```

## Ground rules

- Keep the host framework; this is a component-library change.
- Identify the Skeleton major version before applying any example.
- Separate behavior changes from visual changes.
- Keep labels, business rules, and writes under application control.
- Label adapters and report untested cases explicitly.

## Self-check before answering

- Does each trigger produce one interactive element and one action?
- Were v2 store singletons removed only after their last trigger?
- Do both builds submit the same `FormData`?
- Does dark mode still work, and from one mechanism?
- Do remaining Tailwind or preset classes still have CSS behind them?
- Which `@skeletonlabs` packages remain, and who still needs them?

## Common pitfalls

- Applying v2 examples (stores, `variant-*`) to a later Skeleton, or the reverse.
- Removing Skeleton CSS while markup still uses `btn` and `card`.
- Assuming Lily SwitchButton submits a value like Skeleton's hidden input.
- Keeping `Portal` or `Positioner` wrappers around a native `dialog`.
- Mapping numbered shades one to one instead of mapping roles.
- Losing focus return when a modal store call becomes local state.

## Example prompt

> Our SvelteKit app uses Skeleton with the cerberus theme for dialogs,
> switches, tabs, and toasts. Replace those with Lily Svelte headless
> components, keep Tailwind for now, keep form payloads unchanged, and
> plan a later move to a Lily theme.

## Learn more

- [Skeleton documentation](https://www.skeleton.dev/) covers installation, themes, presets, and framework components for each version.
- [Zag.js](https://zagjs.com/) documents the state machines behind Skeleton's framework components.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog and themes. Check examples against the installed package.
- [[lily-design-system-svelte]] and [[lily-design-system-react]] cover the target bindings.
- [[ui-framework-from-ark-ui-into-lily]] and [[ui-framework-from-daisyui-into-lily]] cover related sources.
- [[accessibility-testing]], [[screen-reader-testing]], and [[visual-testing]] cover complementary checks.
