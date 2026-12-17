---
name: ui-framework-from-ark-ui-into-lily
description: Use when replacing Ark UI components (React, Vue, Svelte, or Solid, built on Zag.js state machines) or direct Zag.js machines with Lily Design System, or reviewing a partial conversion for behavior, forms, accessibility, and styling. Keeps the host framework. Differs from [[ui-framework-from-base-ui-into-lily]] (React-only primitives) and [[ui-framework-from-skeleton-into-lily]] (Zag.js plus Tailwind presets); use [[lily-design-system-react]], [[lily-design-system-vue]], or [[lily-design-system-svelte]] for the target binding.
---

# UI Framework from Ark UI into Lily

Replace an Ark UI composition with the smallest Lily Design System
composition that keeps what people can do. Ark UI wraps Zag.js state
machines in compound components such as `Dialog.Root`, `Dialog.Trigger`,
and `Dialog.Content`, and ships one API across React, Vue, Svelte, and
Solid. Lily ships one headless component per pattern per framework, mostly
on native elements, with no state machine and no CSS. The work is to
decide which machine behavior people actually rely on, and where it lives
after the change.

For an implementation request, change the code and run the checks. For
a plan or review, use the same method to find decisions and missing
evidence. Keep the host framework, routing, data access, and styling tool
unless changing them is in scope.

## Input required

- The Ark UI components, local wrappers, consumers, styles, and tests.
- The resolved `@ark-ui/*` and `@zag-js/*` versions from the lockfile,
  and any direct `useMachine` or `normalizeProps` use.
- The host framework and target Lily package, such as
  `@lilydesignsystem/react-headless`, `@lilydesignsystem/vue-headless`,
  `@lilydesignsystem/svelte-headless`, or `@lilydesignsystem/solid-headless`.
- The styling layer: Panda CSS, Park UI recipes, Chakra UI v3, plain CSS on
  `data-scope` and `data-part`, or utility classes.
- Supported browsers, input methods, locales, text direction, and rendering
  mode, including server rendering and shadow DOM.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions that change
the work, in one batch.

1. Which components or journeys are in scope, and which framework binding?
2. Is Ark UI used directly, or through Park UI, Chakra UI v3, or a local kit?
3. Should the current appearance stay, or is a Lily theme part of the change?
4. Which props, `data-part` selectors, events, or form fields have outside consumers?
5. Which Ark behaviors (typeahead, positioning, lazy mounting, collections) are required?

## Method

### 1. Find the real dependency boundary

Start with manifests, lockfiles, imports, and re-exports. Ark components
often sit behind a design-kit layer, so follow each wrapper to an ordinary
use and its most demanding use. Adapt these read-only searches.

```sh
rg -n '@ark-ui/(react|vue|svelte|solid)|@zag-js/|@park-ui/|@chakra-ui/react'
rg -n '\.(Root|RootProvider|Context|Trigger|Positioner|Content|HiddenInput|ItemIndicator)\b'
rg -n 'onOpenChange|onValueChange|onCheckedChange|onHighlightChange|asChild|lazyMount|unmountOnExit'
rg -n 'createListCollection|createTreeCollection|createToaster|useMachine|normalizeProps'
rg -n 'EnvironmentProvider|LocaleProvider|Portal|data-scope=|data-part=|\[data-state'
```

Treat matches as leads and check the import behind each symbol. Record
any `EnvironmentProvider` (shadow DOM or iframe root), `LocaleProvider`
(direction and locale), `Portal`, or toaster created outside the visible
component. These supply behavior that disappears silently.

### 2. Capture an interaction before replacing it

Pick one complete journey and record it against the Ark build: accessible
name, role, state, focus sequence, submitted data, and result. Include
loading, rejection, cancellation, a second opening, and right-to-left if
supported. Take screenshots of focus and error states.

Ark change callbacks pass a details object, not a bare value. Log what the
caller actually reads (`details.open`, `details.value`, `details.checked`,
`details.highlightedValue`) and whether it ever rejects a change by not
updating controlled state. Write the regression test at the user boundary,
querying by role and name, not by `data-part`.

### 3. Map each Ark component to a Lily candidate

Inspect the target package exports, types, and rendered HTML. Lily
component names below exist in the catalog. Verify each in the binding you
install, because props differ by framework.

| Ark UI | Lily candidate | Notes |
| --- | --- | --- |
| Dialog | Dialog, AlertDialog | Native `dialog` with `showModal()`; no positioner |
| Drawer | Drawer, Sheet | `side` prop; check swipe and snap points are not needed |
| Popover | Popover | Uses the native popover attribute; check anchoring |
| Tooltip | Tooltip | Caller wires `aria-describedby`, hover, focus, and Escape |
| HoverCard | HoverCard | Bindable `open` |
| Menu | DropdownMenu, Menu, ContextMenu, MenuBar | Items need `role="menuitem"` |
| Select | Select, Listbox, MultiSelect | Prefer native `select` for a simple list |
| Combobox | Combobox | `onSelect` gets the option value; no collection API |
| Listbox | Listbox | Roving focus or active descendant |
| Accordion | AccordionList, AccordionListItem | Built on `details`; check exclusive expansion |
| Collapsible | Collapsible | `summary` is a string prop |
| Tabs | TabBar, TabBarButton, TabPanel | Caller owns the selected value |
| Checkbox | CheckboxInput | Native input; check the indeterminate state |
| RadioGroup | RadioGroup, RadioInput | Native fieldset and radios |
| Switch | SwitchButton | Button with `role="switch"`; no hidden input |
| Toggle, ToggleGroup | ToggleButton, ToggleGroup | `aria-pressed` |
| SegmentGroup | SegmentGroup, SegmentGroupItem | Compare with RadioGroup |
| Field, Fieldset | Field, Fieldset | Field passes `id` and `describedBy` to its child |
| NumberInput, PasswordInput | NumberInput, PasswordInput | Check scrubber and locale formatting |
| PinInput | PinInputDiv, OneTimePasswordInput | Check paste and autofill |
| TagsInput | TagInputDiv | `onadd` can reject a tag |
| Slider | Slider | Native range input; multi-thumb is a gap |
| Progress (linear, circular) | ProgressBar, ProgressCircle, Progress | Check indeterminate |
| FileUpload | FileUpload | Check drop zone and rejected files |
| Steps | StepList, StepListItem | Caller owns the current step |
| Pagination | PaginationNav | Caller builds the links |
| TreeView | TreeList, TreeNav, TreeSelect | Choose by navigation or selection |
| Toast, Toaster | Toast, Sonner | No queue or timers; the application owns them |
| Avatar | Avatar, AvatarImage, AvatarText | Check image fallback timing |
| Carousel, Splitter, Editable | Carousel, Splitter, Editable | Compare keyboard models closely |
| Clipboard, QrCode, SignaturePad | ClipboardCopyButton, QrCodeImage, SignaturePad | |
| DatePicker, ColorPicker | DateInput, ColorInput, or a Lily picker package | Check the add-on packages such as `@lilydesignsystem/svelte-date-time-picker` |
| Timer, Tour, FloatingPanel | Timer, Tour, FloatingPanel | |
| RatingGroup, AngleSlider | FiveStarRatingRadioGroup, AngleSliderRangeInput | Partial matches; verify |

Classify each use as a direct Lily component, a composition, a native
element, a small local adapter, or an unresolved gap. For an adapter, name
the missing behavior and the test that would allow its removal.

### 4. Translate state, callbacks, and collections

Ark keeps two-way state through `open` plus `onOpenChange`, `value` plus
`onValueChange`, and `checked` plus `onCheckedChange`, with
`defaultOpen` and similar props for uncontrolled use. The Svelte binding
also accepts `bind:open` and `bind:checked`. Lily differs per binding:
React uses `open` plus `onChange(value)`, Vue uses named models such as
`v-model:open` and `v-model:checked`, Svelte uses `bind:open` or `bind:checked`, and Solid uses
`open` plus `onChange`. Read each target component before assuming a name.

Unwrap details objects at the call site. Where the Ark callback carried a
reason or highlighted value that business logic reads, keep that logic in
the caller and drive it from the events Lily exposes, or from native
events on the element. Lily callbacks such as the React Dialog `onChange`
report a dismissal; they do not offer a veto before the state changes.

Collections from `createListCollection` or `createTreeCollection` carry
item labels, values, disabled flags, and grouping. Lily Select, Listbox,
and Combobox take ordinary option children. Render the options from the
same data and keep `itemToValue` and `itemToString` logic as plain
functions. Test two items with identical labels.

### 5. Rebuild composition on the correct element

Ark parts render real elements and accept `asChild` to merge props onto a
single child; the Svelte binding takes an `asChild` snippet that receives a
props function. Trace every `asChild` to the element that ends up focused.
Lily components render their own element: a Lily Button is a `button`, a
Collapsible is `details` and `summary`, a Dialog is `dialog`. Do not nest
an interactive child inside them.

Ark's `Positioner` uses floating positioning with placement, offsets,
flipping, and `sameWidth`. Lily Dialog, Drawer, and Sheet use the top layer,
and Popover and Tooltip use the native popover attribute. Remove
positioner wrappers and decide where any anchoring CSS lives. Remove
`Portal` around Lily dialogs; the top layer replaces it. Replace
`lazyMount` and `unmountOnExit` with the Lily behavior: Dialog and Drawer
remove content when closed, so form state inside them resets unless the
caller keeps it.

### 6. Work through a controlled dialog

This React source uses Ark UI with controlled state and a portal.

```tsx
import { useState } from "react"
import { Dialog } from "@ark-ui/react/dialog"
import { Portal } from "@ark-ui/react/portal"

export function ArchiveDialog({ onArchive }: { onArchive: () => void }) {
  const [open, setOpen] = useState(false)
  return (
    <Dialog.Root open={open} onOpenChange={(e) => setOpen(e.open)}>
      <Dialog.Trigger>Archive</Dialog.Trigger>
      <Portal>
        <Dialog.Backdrop />
        <Dialog.Positioner>
          <Dialog.Content>
            <Dialog.Title>Archive project</Dialog.Title>
            <Dialog.Description>You can restore it later.</Dialog.Description>
            <button type="button" onClick={() => { onArchive(); setOpen(false) }}>Archive</button>
            <Dialog.CloseTrigger>Cancel</Dialog.CloseTrigger>
          </Dialog.Content>
        </Dialog.Positioner>
      </Portal>
    </Dialog.Root>
  )
}
```

The Lily React version keeps the caller-owned state. Lily Dialog renders a
native `dialog` only while open, calls `onChange(false)` on Escape or a
native close, and returns focus to the opener. The trigger becomes an
ordinary Button, and the visible heading names the dialog.

```tsx
import { useId, useState } from "react"
import { Button, Dialog } from "@lilydesignsystem/react-headless"

export function ArchiveDialog({ onArchive }: { onArchive: () => void }) {
  const [open, setOpen] = useState(false)
  const titleId = useId()
  const descId = useId()
  return (
    <>
      <Button onClick={() => setOpen(true)}>Archive</Button>
      <Dialog open={open} onChange={setOpen}
        aria-labelledby={titleId} aria-describedby={descId}>
        <h2 id={titleId}>Archive project</h2>
        <p id={descId}>You can restore it later.</p>
        <Button onClick={() => { onArchive(); setOpen(false) }}>Archive</Button>
        <Button onClick={() => setOpen(false)}>Cancel</Button>
      </Dialog>
    </>
  )
}
```

Check the differences explicitly. Ark's backdrop click closed the dialog by
default; Lily keeps it open unless the binding offers and you set a
backdrop option, which protects typed work. The `Portal` and
`Positioner` are gone. Styles that targeted
`[data-scope="dialog"][data-part="content"]` must move to the `.dialog`
class or the `dialog` element, and `::backdrop` replaces
`Dialog.Backdrop`. Run the same test on both versions: open with the
keyboard, press Escape, confirm focus returns to Archive, and confirm a
single call to `onArchive`.

### 7. Keep form submission equal

Ark form controls render a `HiddenInput` part with `name`, `value`, and
`form`, so the native form sees the field. Lily SwitchButton is a
`button` with `role="switch"` and submits nothing; add a hidden input with
the same name and value when checked, or use CheckboxInput where a native
checkbox is acceptable. Ark Select submits through a hidden native
`select` part; Lily Select is a native `select`, and the Lily Combobox exposes no
`name` prop, so add a hidden input for the committed value. Compare
`FormData` from both builds, including unchecked, cleared, disabled, and
reset states. Move Ark `Field.Root` `invalid`, `required`, `HelperText`,
and `ErrorText` into Lily Field `error`, `description`, and `required`,
and, where the binding passes them, spread Field's `id`, `describedBy`, and
`invalid` onto the control.

### 8. Transfer styling without changing semantics

Ark is unstyled; appearance usually comes from selectors such as
`[data-scope="menu"][data-part="item"][data-highlighted]`, Panda recipes,
or Park UI slot recipes. Inventory those selectors and the states they
target: `data-state="open"`, `data-highlighted`, `data-disabled`,
`data-invalid`, and `data-placement`. Rewrite them against Lily's
kebab-case class hooks (such as `.dialog`, `.switch-button`,
`.toggle-button`) and ARIA state (`[aria-checked="true"]`,
`[aria-expanded="true"]`, `[open]`). Keep the correct semantics and change
the selector.

To adopt Lily's look, load a stylesheet from `@lilydesignsystem/themes`
and set the theme on the root. Lily themes use CSS custom properties such
as `--color-primary` and `--color-base-100`; map Panda tokens or Chakra
semantic tokens onto them rather than copying values per component. Test
forced colors, reduced motion, 200% zoom, long translated labels, and
right-to-left.

### 9. Verify and retire the old dependency

Run type checks, component tests, and browser tests after each slice.
Exercise keyboard, mouse, touch, narrow screens, and the supported
engines. Search again for `@ark-ui/`, `@zag-js/`, `@park-ui/`, toaster
instances, `EnvironmentProvider`, `LocaleProvider`, and `data-scope`
selectors. Remove Panda or Park UI only when nothing else uses them. When
the last consumer is gone, update the manifest and lockfile with the
existing package manager and check the clean build.

## Output format

For an implementation, deliver the change and summarize verification. For
a plan, order slices by dependency and risk. For a review, report the
highest-impact behavior gaps first. Use one entry per interaction.

```text
Interaction / entry point
Ark component, parts, and Zag behaviors relied on
Lily binding and component, native element, or adapter
State owner, callback translation, and DOM target
Form payload, keyboard, and failure checks before and after
Styling selectors moved, intentional differences, and rollback
```

## Ground rules

- Keep the host framework; this is a component-library change.
- Use Lily component names and props verified in the installed binding.
- Keep labels, business rules, and writes under application control.
- Preserve keyboard access, focus return, and form payloads.
- Label proposed adapters and report untested cases explicitly.

## Self-check before answering

- Does each trigger produce one interactive element and one action?
- Has every Ark details-object callback been unwrapped where it is read?
- Do both builds submit the same `FormData`?
- Were providers, portals, and the toaster removed only after their last use?
- Do `data-part` selectors still match anything, or have they moved?
- Which `@ark-ui` or `@zag-js` packages remain, and who still needs them?

## Common pitfalls

- Assuming Lily SwitchButton submits a value like Ark's hidden input.
- Leaving a `Portal` or `Positioner` around a native `dialog`.
- Expecting a backdrop click to close a Lily dialog by default.
- Losing typeahead, grouping, or disabled items when dropping a collection.
- Keeping `data-scope` and `data-part` CSS that no longer matches.
- Treating Lily Toast as a toaster with a queue, timers, and placement.

## Example prompt

> Replace the Ark UI dialog, select, and switch in our Vue settings page
> with Lily Vue headless components. Keep the current Panda styling for
> now, keep the form payload identical, and list any Zag behavior we lose.

## Learn more

- [Ark UI documentation](https://ark-ui.com/) covers components, composition with `asChild`, and styling with data attributes.
- [Zag.js](https://zagjs.com/) documents the state machines and their events.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog. Check examples against the installed package.
- [[lily-design-system-react]], [[lily-design-system-vue]], and [[lily-design-system-svelte]] cover the target bindings.
- [[ui-framework-from-base-ui-into-lily]] and [[ui-framework-from-skeleton-into-lily]] cover related sources.
- [[accessibility-testing]], [[screen-reader-testing]], and [[visual-testing]] cover complementary checks.
