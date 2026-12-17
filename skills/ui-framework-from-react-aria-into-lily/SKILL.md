---
name: ui-framework-from-react-aria-into-lily
description: Use when replacing React Aria Components (react-aria-components), React Aria hooks (react-aria with react-stately), or local wrappers built on them with Lily Design System components, or reviewing such a conversion for behavior, accessibility, internationalization, validation, and styling. Covers onPress, isSelected-style props, slots, collections with keys, render-prop class names, and data-* states. Use [[ui-framework-from-base-ui-into-lily]] or [[ui-framework-from-radix-ui-into-lily]] for other headless sources and [[lily-design-system-react]] for the target binding.
---

# UI Framework from React Aria into Lily

Replace React Aria with the smallest Lily Design System composition that
keeps what people can do. React Aria comes in two layers from Adobe:
React Aria Components (`react-aria-components`), which render DOM with
slots and render props, and the lower-level hooks (`react-aria` plus
state hooks from `react-stately`), which return props for markup the
team writes. Both normalize pointer, touch, and keyboard input, ship
locale-aware dates and numbers, and implement rich collections such as
grids, trees, and tables. Lily components are mostly single native
elements with props and an `onChange` callback. Expect a conversion that
simplifies common controls and leaves a few complex widgets as declared
gaps.

For an implementation request, change the code and run the checks. For a
plan or review, use the same method to list decisions and missing
evidence. Keep React, routing, data access, and styling tools stable
unless changing them is in scope. React Spectrum (`@adobe/react-spectrum`
or Spectrum 2) is a styled layer on React Aria; convert its appearance
with a Lily theme.

## Input required

- The React Aria imports, local wrappers, consumers, styles, and tests.
- Which layer each wrapper uses: components, hooks, or both, and the
  resolved versions of `react-aria-components`, `react-aria`,
  `react-stately`, and `@internationalized/date` or `@internationalized/number`.
- The target Lily binding (normally `@lilydesignsystem/react-headless`),
  its installed version, and the theme decision.
- Supported locales, text directions, calendars, browsers, and input
  methods, including touch and screen readers.
- The boundary of the change and the behavior that must survive it.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions that change
the work, in one batch.

1. Which components or journeys are in scope?
2. Which locales, calendars, and number formats must keep working?
3. Do forms use `validationBehavior="native"` or `"aria"`, and where do server errors come from?
4. Which complex collections (Table, GridList, Tree, TagGroup, drag and drop) are in scope?
5. Should the current look stay, or is a Lily theme part of the change?

## Method

### 1. Find the real dependency boundary

Start with the manifest, lockfile, and re-exports. Follow each wrapper to
an ordinary use and its most demanding use. Hook-based wrappers hide
React Aria behind local markup, so search for hooks as well as
components. Adapt these read-only searches to the tree.

```sh
rg -n 'react-aria-components|"react-aria"|react-stately|@react-aria/|@react-stately/|@internationalized/'
rg -n 'use(Button|Press|FocusRing|Hover|Overlay|ModalOverlay|Menu|ListBox|ComboBox|Select|Dialog|Field|TextField|Checkbox|Switch|Tabs|Table|DatePicker|Locale|Collator|Filter)\b'
rg -n 'onPress|isDisabled|isPending|isSelected|isOpen|isInvalid|selectedKey|selectionMode|onSelectionChange|onAction'
rg -n 'slot="(title|description|errorMessage|label)"|RouterProvider|I18nProvider|validationBehavior|validationErrors'
rg -n 'data-(pressed|hovered|focused|focus-visible|selected|disabled|invalid|entering|exiting|placement|open)|tailwindcss-react-aria-components|className=\{\(\{'
```

Treat matches as leads and confirm the import behind each symbol. Record
providers: `I18nProvider` sets the locale, `RouterProvider` lets
`href` props use client routing, and a `Form` with `validationErrors`
feeds server errors into fields.

### 2. Capture an interaction before replacing it

Pick one complete journey and record the accessible name, role, state,
focus sequence, submitted data, announcements, and result. React Aria
does a lot invisibly: `onPress` fires once across mouse, touch, pen,
keyboard, and virtual cursor; press is cancelled when the pointer leaves;
`isPending` keeps a button focusable and announces progress; menus have
typeahead; date fields are segmented per locale. Record which of these
each journey needs.

Run the journey in at least one right-to-left locale and one locale with
a different date order. Write the regression test at the user boundary:
query by role and name, press keys, and read `FormData`.

### 3. Map each component to a Lily candidate

Verify every candidate against the installed package. These names come
from the Lily React headless catalog.

| React Aria | Lily candidate | Notes |
| --- | --- | --- |
| Button | Button | `onPress` becomes `onClick`; see step 4. |
| ToggleButton, ToggleButtonGroup | ToggleButton, ToggleGroup | ToggleGroup is a labelled container only. |
| Link, Breadcrumbs | ActionLink or a native `<a>`, BreadcrumbNav | Client routing moves to the app's router link. |
| DialogTrigger, Modal, ModalOverlay, Dialog | Dialog | Native `<dialog>`; name it with `aria-labelledby` on the heading. |
| Dialog with `role="alertdialog"` | AlertDialog | `title` and `description` props. |
| MenuTrigger, Menu, MenuItem, Section | DropdownMenu with MenuItem and MenuGroup | `onAction` becomes item click handlers. |
| SubmenuTrigger | none confirmed | Check MenuBar or keep a local adapter. |
| Popover | Popover | Native `popover="auto"`; no placement logic. |
| TooltipTrigger, Tooltip | Tooltip | `triggerId` handles hover, focus, and Escape. |
| Select, ListBox | Select (native) or Listbox | Native select first. |
| ComboBox, Autocomplete | Combobox or Autosuggest | Compare filtering and the empty state. |
| SearchField | SearchInput | Check the clear button and Escape. |
| TextField, Label, Input, TextArea, Text, FieldError | Field with TextInput, EmailInput, or TextAreaInput | See step 5. |
| NumberField | NumberInput | Locale formatting and steppers differ; see step 6. |
| Checkbox, CheckboxGroup | CheckboxInput, CheckboxGroup | Native inputs. |
| RadioGroup, Radio | RadioGroup with RadioInput | |
| Switch | SwitchButton | No hidden input; add one if the form needs it. |
| Slider | Slider or RangeInput | One thumb; range sliders need checking. |
| Tabs, TabList, Tab, TabPanel | TabBar, TabBarButton, and TabPanel | Caller owns `selectedKey`. |
| Disclosure, DisclosureGroup | Collapsible, AccordionList with AccordionListItem | `<details>` based. |
| DateField, DatePicker, DateRangePicker | DateInput, DateField, DateRange, CalendarRangePicker | Compare calendars and locales. |
| Calendar, RangeCalendar | CalendarTable, CalendarMonthTable, CalendarRangePicker | |
| TimeField | TimeInput | |
| Table | Table or DataTable | Sorting, selection, and resizing stay in app code. |
| GridList, Tree | Listbox, TreeList, or TreeNav | Grid keyboard models may have no direct match. |
| TagGroup | TagGroup | Check removal keys. |
| Meter, ProgressBar | Meter, ProgressBar or Progress | |
| ColorPicker and color parts | ColorInput | Most color parts are gaps. |
| DropZone, FileTrigger | FileUpload, FileInput | Compare drag and drop and paste. |
| Toolbar, Separator, Form, Group | ToolBar, Separator, Form, Fieldset or InputGroup | |
| ToastRegion, Toast, ToastQueue | Sonner with Toast | Lily gives live regions, not a queue. Some versions export these with an `UNSTABLE_` prefix. |
| VisuallyHidden | ScreenReaderSpan | The theme must supply the hiding rule. |

Drag and drop, virtualized collections, `useFilter` with `useCollator`,
and `RouterProvider` have no Lily counterpart. Keep them as application
code, a local adapter, or a staged gap with React Aria still in place.

### 4. Translate props, events, and collections

React Aria uses its own vocabulary. Translate each prop by meaning:

- `isDisabled`, `isRequired`, `isReadOnly`, `isInvalid` become
  `disabled`, `required`, `readOnly`, and `aria-invalid`.
- `isSelected` and `onChange` on Switch or Checkbox become `checked` and
  `onChange`. `isOpen` and `onOpenChange` become `open` and `onChange`.
- `onPress` becomes `onClick`. React Aria's press event carries
  `pointerType`; if a handler branches on it, keep that logic deliberately.
- `isPending` has no Lily prop. Rebuild it as the focusable busy pattern
  in [[ui-framework-from-base-ui-into-lily]], with `aria-disabled`,
  `aria-busy`, and an announcement the application supplies.

Collections use `items` plus `id` keys, `selectedKey` or
`selectedKeys` (a `Set` or `"all"`), and `onSelectionChange`. Lily
works with strings, options, and children. Convert keys to the strings
the form submits, convert a `Set` to an array where needed, and handle
`"all"` explicitly. `onAction` on a Menu, keyed by item, becomes a click
handler on each MenuItem.

Slots such as `<Heading slot="title">` and `<Text slot="description">`
wired names and descriptions automatically. In Lily, put `id`s on the
elements and pass `aria-labelledby` and `aria-describedby` yourself.

### 5. Work through a validated text field

This React Aria Components field shows a description and a server
error.

```tsx
import { FieldError, Input, Label, Text, TextField } from "react-aria-components"

type Props = { value: string; onChange: (v: string) => void; error?: string
  t: { label: string; help: string } }

export function EmailField({ value, onChange, error, t }: Props) {
  return (
    <TextField name="email" type="email" isRequired value={value}
      onChange={onChange} isInvalid={!!error}>
      <Label>{t.label}</Label>
      <Input className={({ isFocusVisible }) => isFocusVisible ? "ring" : ""} />
      <Text slot="description">{t.help}</Text>
      <FieldError>{error}</FieldError>
    </TextField>
  )
}
```

Lily Field renders the label with `htmlFor`, a description with the ID
`<inputId>-desc`, and an error with `<inputId>-error` and `role="alert"`.
It does not set `aria-describedby` or `aria-invalid` on the child, so
the Lily version sets them on the input.

```tsx
import { EmailInput, Field } from "@lilydesignsystem/react-headless"

type Props = { value: string; onChange: (v: string) => void; error?: string
  t: { label: string; help: string } }

export function EmailField({ value, onChange, error, t }: Props) {
  const describedBy = error ? "email-desc email-error" : "email-desc"
  return (
    <Field label={t.label} description={t.help} error={error} required inputId="email">
      <EmailInput id="email" name="email" label={t.label} value={value}
        onChange={onChange} required aria-invalid={error ? true : undefined}
        aria-describedby={describedBy} />
    </Field>
  )
}
```

The render-prop class becomes a `:focus-visible` rule in CSS. The
`role="alert"` error is announced as soon as it appears. Check how the
old FieldError was announced, agree whether the new behavior is wanted,
and render the error only after submit or blur so it does not interrupt
typing. With `validationBehavior="native"`, React Aria also showed the
browser's own validation messages in FieldError. Lily leaves native
validation to the browser, so decide where those messages appear and
test an empty required field, a malformed address, and a server error.
If the field sits in a `Form` with `validationErrors`, move that mapping
into the caller.

### 6. Keep internationalization working

React Aria formats and parses through `@internationalized/date` and
`@internationalized/number` and reads the locale from `I18nProvider` or
the browser. Lily ships no translated strings and relies on native
inputs where it can. List every place the old component formatted,
parsed, or announced in a locale: number fields with grouping and
currency, date fields with segment order and non-Gregorian calendars,
and built-in strings such as "Clear" or "Dismiss" that React Aria
translated. Supply those strings from the application's translation
catalog. Keep `@internationalized/*` for business logic if the app uses
it outside the components. Set `dir` and `lang` on the document, since
there is no provider to do it.

### 7. Transfer styling without changing semantics

React Aria Components style through `data-*` attributes and render-prop
`className` or `style` functions. Rewrite each against the Lily DOM:

- `[data-pressed]` becomes `:active`; `[data-hovered]` becomes `:hover`
  inside `@media (hover: hover)` to keep touch behavior close.
- `[data-focus-visible]` becomes `:focus-visible`.
- `[data-selected]` becomes `[aria-selected="true"]`, `[aria-checked="true"]`,
  or `:checked`, depending on the element.
- `[data-disabled]` and `[data-invalid]` become `:disabled` or
  `[aria-disabled="true"]`, and `[aria-invalid="true"]`.
- `[data-entering]`, `[data-exiting]`, and `[data-placement]` have no
  equivalent; use `@starting-style`, native `[open]` or `:popover-open`,
  and your own positioning.

Remove `tailwindcss-react-aria-components` once no `data-*` variants it
provides remain. Lily headless packages ship no CSS; style the
kebab-case root classes such as `.email-input` and `.field`, or adopt a
theme from `@lilydesignsystem/themes`. Make behavior and appearance
separate, reviewable steps.

### 8. Verify and retire the old dependency

Run type checks, component tests, and production browser tests after
each slice. Exercise keyboard, mouse, touch, pen if supported, narrow
screens, and every supported engine. Use real touch devices for anything
that relied on `usePress`, because synthetic tests hide scroll and
cancel differences. Check screen reader output for names, descriptions,
and live announcements, and say whether you heard speech or inspected
the tree.

Search again for `react-aria`, `react-stately`, `@react-aria/`,
`onPress`, and `data-pressed`. When the last consumer is gone, remove
the packages with the existing package manager, keeping
`@internationalized/*` if business code still uses it. Inspect the
production bundle and confirm the clean build and the rollback path.

## Output format

For an implementation, deliver the change and summarize verification.
For a plan, order slices by dependency and risk. For a review, report
the highest-impact gaps first, one entry per interaction.

```text
Interaction / entry point
React Aria layer, components or hooks, providers, and evidence
Lily component, native element, or adapter
Prop, key, and event translation, and the state owner
Locale, validation, and form payload checks before and after
Selectors rewritten
Intentional differences, unresolved gaps, and rollback
```

## Ground rules

- Verify every Lily export and prop in the installed package.
- Keep every visible and announced string under application control and translated.
- Preserve locale-aware parsing and formatting, or record the loss explicitly.
- Preserve the submitted names and values when keys become strings.
- Restrict changes to the requested scope and report untested cases.

## Self-check before answering

- Does each former `onPress` control fire once per activation on touch and keyboard?
- Are `isPending` actions still focusable, announced, and guarded?
- Do names and descriptions that came from slots still reach the right element?
- Do dates and numbers parse and display correctly in every supported locale?
- Do errors appear, and get announced, at the same moments as before?
- Which React Aria packages remain, and who still uses them?

## Common pitfalls

- Renaming `onPress` to `onClick` without checking handlers that read `pointerType`.
- Passing a `Set` of keys where Lily expects a string.
- Losing slot-based `aria-describedby` links when a field is rebuilt.
- Replacing a NumberField or DatePicker and silently dropping locale support.
- Leaving `data-pressed` or `data-focus-visible` styles that now match nothing.
- Treating drag and drop or virtualized collections as easy swaps.

## Example prompt

> Replace the React Aria TextField, Select, and DialogTrigger wrappers in
> our checkout with Lily. Keep German and Arabic working, keep server
> errors under the right fields, and show the form payload and focus
> order before and after.

## Learn more

- [React Aria documentation](https://react-aria.adobe.com/) describes the components, hooks, collections, and styling with data attributes.
- [React Aria forms guide](https://react-spectrum.adobe.com/react-aria/forms.html) explains validation behavior and server errors.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog and themes. Check them against the installed package.
- [[lily-design-system-react]] covers the React binding.
- [[ui-framework-from-base-ui-into-lily]] and [[ui-framework-from-radix-ui-into-lily]] cover other headless sources.
- [[accessibility-testing]], [[screen-reader-testing]], and [[visual-testing]] cover complementary checks.
