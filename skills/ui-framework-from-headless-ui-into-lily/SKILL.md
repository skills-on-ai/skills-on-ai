---
name: ui-framework-from-headless-ui-into-lily
description: Use when replacing Headless UI by Tailwind Labs (@headlessui/react or @headlessui/vue), its render props, slots, as prop, anchor positioning, Transition components, and data-* state attributes, with Lily Design System components in the same framework, or reviewing such a conversion. Use [[lily-design-system-react]] or [[lily-design-system-vue]] for the target binding, [[ui-framework-from-radix-ui-into-lily]] or [[ui-framework-from-react-aria-into-lily]] for other headless sources, and [[web-framework-from-vue-into-react]] or similar only when the framework itself changes.
---

# UI Framework from Headless UI into Lily

Replace Headless UI components with the smallest Lily Design System
composition that keeps what people can do. Headless UI ships unstyled,
accessible widgets for React and Vue, designed to be styled with
Tailwind CSS. Its components expose state through render props in React
(`{({ open }) => ...}`), scoped slots in Vue (`v-slot="{ open }"`), and,
in React version 2, `data-*` attributes such as `data-open`,
`data-focus`, and `data-checked`. Lily components are mostly single
elements built on native HTML, with state passed in as props and changes
reported through `onChange` in React or `v-model` in Vue.

For an implementation request, change the code and run the checks. For a
plan or review, use the same method to list decisions and missing
evidence. Keep React or Vue, routing, data access, and Tailwind stable
unless changing them is in scope. Tailwind Plus (formerly Tailwind UI)
templates are built on Headless UI, so a project that copied them is in
scope here too.

## Input required

- The Headless UI imports, local wrappers, consumers, styles, and tests.
- The framework and resolved version: `@headlessui/react` 1.x or 2.x, or
  `@headlessui/vue` 1.x. The APIs differ between them.
- The target Lily binding (`@lilydesignsystem/react-headless` or
  `@lilydesignsystem/vue-headless`), its installed version, and the theme
  decision.
- Supported browsers, input methods, languages, and rendering modes.
- The boundary of the change and the behavior that must survive it.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions that change
the work, in one batch.

1. Which components or journeys are in scope?
2. Is Tailwind staying, and should the current look stay or move to a Lily theme?
3. Do forms rely on the hidden inputs Headless UI renders when a control has a `name`?
4. Do Listbox or Combobox values hold objects, and what must the server receive?
5. Which enter and leave transitions are part of the design rather than decoration?

## Method

### 1. Find the real dependency boundary

Start with the manifest, lockfile, and re-exports, then follow each
wrapper to an ordinary use and its most demanding use. Version 2 renamed
dot-notation parts (`Menu.Button`) to separate exports (`MenuButton`), so
search for both. Adapt these read-only searches to the tree.

```sh
rg -n '@headlessui/(react|vue)|@headlessui/tailwindcss|@heroicons/'
rg -n '\b(Menu|Listbox|Combobox|Popover|Disclosure|Dialog|Tab|Switch|RadioGroup)\.(Button|Items|Item|Options|Option|Panel|Panels|List|Group|Input|Label|Title)'
rg -n 'anchor=|as=\{|:as=|v-slot=|#default=|\(\{ *(open|focus|active|selected|checked|close)'
rg -n 'Transition(Child|Root)?|transition\b|data-(open|closed|focus|hover|active|selected|checked|disabled|enter|leave)'
rg -n 'ui-(open|closed|active|selected|checked|disabled|focus-visible):|data-\[(open|focus|checked)\]:|--(button|input)-width'
```

Treat matches as leads and confirm the import behind each symbol. Record
`by` comparators, `multiple` selections, `name` props, `immediate` or
`virtual` on Combobox, `static` or `unmount={false}` panels, and any
`PopoverGroup` or `CloseButton` that coordinates closing.

### 2. Capture an interaction before replacing it

Pick one complete journey and record the accessible name, role, state,
focus sequence, submitted data, and result. Headless UI supplies focus
return after Dialog closes, typeahead in Menu and Listbox, roving focus in
RadioGroup and Tab, scroll locking, outside-click closing, and the
`inert` page behind a Dialog. Record which of these each journey needs.

Write the regression test at the user boundary: query by role and name,
press keys, and read `FormData` or the Vue form payload. Avoid
asserting on `data-headlessui-state` or generated `headlessui-*` IDs.

### 3. Map each component to a Lily candidate

Verify every candidate against the installed package. These names come
from the Lily headless catalog.

| Headless UI | Lily candidate | Notes |
| --- | --- | --- |
| Button | Button | Native button either way. |
| Dialog, DialogPanel, DialogTitle, DialogBackdrop | Dialog | Name it from the title with `aria-labelledby`; `::backdrop` replaces the backdrop. |
| Dialog for confirmation | AlertDialog | Only for messages needing acknowledgment. |
| Dialog sliding from an edge | Sheet or Drawer | `side` prop. |
| Menu, MenuButton, MenuItems, MenuItem | DropdownMenu with MenuItem | Lily renders the trigger from `label` or `trigger`. |
| MenuSection, MenuHeading, MenuSeparator | MenuGroup, Separator | Check group labelling. |
| Listbox and its parts | Select (native) or Listbox | Native select first; see step 5. |
| Combobox and its parts | Combobox | Lily separates typed text (`value`) from the chosen value (`onSelect`). |
| Popover, PopoverButton, PopoverPanel | Popover | Native `popover="auto"`; `PopoverGroup` has no equivalent. |
| Disclosure, DisclosureButton, DisclosurePanel | Collapsible | `<details>` and `<summary>`. |
| Several Disclosures as an accordion | AccordionList with AccordionListItem | |
| TabGroup, TabList, Tab, TabPanels, TabPanel | TabBar, TabBarButton, and TabPanel | Caller owns the selected index. |
| Switch | SwitchButton | No hidden input; see the Radix notes on form data. |
| Checkbox | CheckboxInput | Native input. |
| RadioGroup, Radio | RadioGroup with RadioInput | RadioGroup is a `<fieldset>`. |
| Field, Label, Description | Field | Field takes `label` and `description` as props. |
| Fieldset, Legend | Fieldset | |
| Input, Select, Textarea | TextInput, Select, TextAreaInput | Or a typed input such as EmailInput. |
| Transition, TransitionChild | none | Use CSS on native state; see step 6. |

`CloseButton`, `useClose`, `PopoverGroup`, and Combobox `virtual`
scrolling have no Lily counterpart. Rebuild the needed part as a small
local adapter with a test, or keep Headless UI for that widget until a
solution exists.

### 4. Replace render props, slots, and the as prop

Every render prop or scoped slot is a value the old component computed
and the caller read. Name each one and find its new source:

- `open` comes from the caller's own state, because Lily Dialog,
  DropdownMenu, Popover, and Collapsible take `open` and report changes.
- `focus` and `active` (the highlighted item) become CSS `:focus` or
  `:focus-visible` on the item, because Lily menus move real focus.
- `selected` and `checked` become `aria-selected`, `aria-checked`, or the
  native `:checked` state.
- `close` becomes a call that sets the caller's `open` to false.

`as` swapped the rendered element, often to a router link or a
`Fragment`. Decide which element now owns activation and keep exactly one
interactive element per trigger. In Vue, map `v-model` and `@update:modelValue`
onto the Lily component's `v-model` or `v-model:open`. Dialog in Headless
UI requires `onClose` (React) or `@close` (Vue), which only reports a
request; Lily Dialog changes `open` itself and reports the new value.
Keep any guard that refused to close, such as an unsaved-changes check,
and use `dismissible={false}` where Escape must not close.

### 5. Work through a Listbox with object values

This React source picks a person and submits it with a form.

```tsx
import { Field, Label, Listbox, ListboxButton, ListboxOption,
  ListboxOptions } from "@headlessui/react"

type Person = { id: string; name: string }
type Props = { people: Person[]; value: Person; onChange: (p: Person) => void; text: string }

export function AssigneePicker({ people, value, onChange, text }: Props) {
  return (
    <Field>
      <Label>{text}</Label>
      <Listbox name="assignee" value={value} by="id" onChange={onChange}>
        <ListboxButton>{value.name}</ListboxButton>
        <ListboxOptions anchor="bottom start" className="w-(--button-width)">
          {people.map((p) => (
            <ListboxOption key={p.id} value={p} className="data-focus:bg-sky-100">
              {p.name}
            </ListboxOption>
          ))}
        </ListboxOptions>
      </Listbox>
    </Field>
  )
}
```

With an object value and a `name`, Headless UI encodes the object into
several hidden inputs with square-bracket names, such as `assignee[id]`
and `assignee[name]`. Read the real `FormData` before converting. A native
select submits one string, which is usually what the server needs.

```tsx
import { Field, Select } from "@lilydesignsystem/react-headless"

type Person = { id: string; name: string }
type Props = { people: Person[]; value: Person; onChange: (p: Person) => void; text: string }

export function AssigneePicker({ people, value, onChange, text }: Props) {
  return (
    <Field label={text} inputId="assignee">
      <Select id="assignee" name="assignee" label={text} value={value.id}
        onChange={(id) => onChange(people.find((p) => p.id === id) ?? value)}>
        {people.map((p) => <option key={p.id} value={p.id}>{p.name}</option>)}
      </Select>
    </Field>
  )
}
```

The server now receives `assignee=<id>`. If it read the old nested
fields, change the server and the client together or add the extra
hidden inputs explicitly. The Vue equivalent uses
`<Select v-model="assigneeId" label="..." name="assignee">` from
`@lilydesignsystem/vue-headless`. If options need rich content such as
avatars, use Lily Listbox with a hidden input, and test typeahead, Home,
End, and two options with identical names.

### 6. Replace anchoring and transitions

Version 2 positions popups with the `anchor` prop (built on Floating UI)
and exposes `--button-width` and `--input-width`. Lily headless
components do not position anything. Use CSS anchor positioning with a
fallback, or a small positioning adapter, and test near each viewport
edge, at 200% zoom, and with long labels. Native popovers and modal
dialogs live in the top layer, so remove `z-index` and portal workarounds
once nothing depends on them.

`Transition` and the `transition` prop drive `data-closed`,
`data-enter`, and `data-leave` classes, and keep content mounted until
the leave animation ends. Lily Dialog, Sheet, and Drawer unmount when
closed, so exit animations need `@starting-style`, `transition-behavior:
allow-discrete`, or acceptance that they go. Respect
`prefers-reduced-motion` in either case.

### 7. Transfer styling without changing semantics

Rewrite each state selector against the Lily DOM:

- `data-open:` or `ui-open:` becomes `open:` for `<details>` and
  `<dialog>`, `aria-expanded:` on a trigger, or a `:popover-open` rule.
- `data-focus:` or `ui-active:` on menu items becomes `focus:` or
  `focus-visible:`.
- `data-checked:` becomes `aria-checked:` on SwitchButton or `checked:`
  on a native input.
- `data-selected:` becomes `aria-selected:` or `checked:` on an
  `<option>`, which browsers style only in part.
- `data-disabled:` becomes `disabled:` or `aria-disabled:`.

Remove `@headlessui/tailwindcss` once no `ui-*` variants remain. Lily
roots carry kebab-case classes such as `.select` and `.switch-button`,
so you can keep Tailwind utilities through `className` or `class`, or adopt
a theme from `@lilydesignsystem/themes` and delete the utilities.
`@heroicons/react` and `@heroicons/vue` can stay; Lily ships no icon set.

### 8. Verify and retire the old dependency

Run type checks, component tests, and production browser tests after
each slice. Exercise keyboard, mouse, touch, narrow screens, and every
supported engine. Check screen reader output where names, roles, or
announcements changed. Recheck server rendering and hydration, because
Headless UI and Lily generate IDs differently.

Search again for `@headlessui/`, `ui-` variants, and `data-headlessui`
selectors. When the last consumer is gone, remove the package and the
Tailwind plugin with the existing package manager, inspect the
production bundle, and confirm the clean build and the rollback path.

## Output format

For an implementation, deliver the change and summarize verification.
For a plan, order slices by dependency and risk. For a review, report
the highest-impact gaps first, one entry per interaction.

```text
Interaction / entry point
Headless UI parts, version, render props or slots read, and evidence
Lily component, native element, or adapter
State owner, trigger element, and v-model or callback translation
Form payload, focus, and dismissal checks before and after
Selectors and transitions rewritten
Intentional differences, unresolved gaps, and rollback
```

## Ground rules

- Read the real form payload before changing a control that had a `name`.
- Verify every Lily export and prop in the installed binding.
- Keep labels, descriptions, and translations under application control.
- Give each open state and Escape handler one owner.
- Restrict changes to the requested scope and report untested cases.

## Self-check before answering

- Has every render prop or slot value found a new, tested source?
- Does each former `as` trigger render exactly one interactive element?
- Does the server receive the same fields, or did both sides change together?
- Do `data-*` and `ui-*` variants still match anything?
- Which Headless UI imports and plugins remain, and who still uses them?

## Common pitfalls

- Treating `onClose` as a change of state rather than a request.
- Losing nested object fields that a Listbox or Combobox submitted.
- Expecting Lily to position popups the way the `anchor` prop did.
- Keeping `Transition` wrappers around components that now unmount.
- Mixing version 1 dot-notation and version 2 exports in the same search and missing half the uses.

## Example prompt

> Replace the Headless UI Listbox, Menu, and Dialog in our React app with
> Lily, keeping Tailwind. Show the form payload before and after, confirm
> keyboard users can open, choose, and close, and list any transition we
> lose.

## Learn more

- [Headless UI React documentation](https://headlessui.com/react/menu) describes the version 2 components, data attributes, and anchoring.
- [Headless UI Vue documentation](https://headlessui.com/v1/vue/menu) describes the Vue components, slots, and `v-model`.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog and themes. Check them against the installed package.
- [[lily-design-system-react]] and [[lily-design-system-vue]] cover the bindings.
- [[ui-framework-from-radix-ui-into-lily]], [[ui-framework-from-react-aria-into-lily]], and [[ui-framework-from-base-ui-into-lily]] cover other headless sources.
- [[accessibility-testing]], [[screen-reader-testing]], and [[visual-testing]] cover complementary checks.
