---
name: ui-framework-from-spectrum-into-lily
description: Use when replacing Adobe Spectrum implementations (React Spectrum @adobe/react-spectrum or @react-spectrum/s2, Spectrum Web Components sp-*, or Spectrum CSS classes) with Lily Design System headless components, or reviewing a partial conversion for behavior, accessibility, and styling parity. Differs from [[ui-framework-from-react-aria-into-lily]], which covers unstyled React Aria hooks and components, because Spectrum adds a Provider, style props, and Adobe's visual language. Use [[lily-design-system-react]] or [[lily-design-system-web-components]] for the target binding.
---

# UI Framework from Spectrum into Lily

Replace Adobe Spectrum components with the smallest Lily Design System
composition that preserves what people can do. Spectrum has three
implementations: React Spectrum (`@adobe/react-spectrum`, and Spectrum 2 in
`@react-spectrum/s2`), Spectrum Web Components (`@spectrum-web-components/*`,
elements named `sp-*`), and Spectrum CSS (`@spectrum-css/*`, classes such as
`.spectrum-Button`). Identify which one each screen uses before planning.

React Spectrum is built on React Aria, so its keyboard, focus, and
internationalization behavior is unusually thorough. That raises the bar
for a replacement: Lily headless components ship semantics and behavior
with no CSS, and each Spectrum behavior must be checked, not assumed.

For an implementation request, change the code and run the checks. For a
plan or review, use the same method to identify decisions and missing
evidence. Keep routing, data access, and the host framework stable unless
changing them is in scope.

## Input required

- The Spectrum implementation and versions in use, including icon packages
  (`@spectrum-icons/workflow`, `@spectrum-icons/ui`) and any `@react-aria` or
  `@react-stately` imports used alongside it.
- The components, local wrappers, consumers, styles, and tests in scope.
- The target Lily binding and installed version.
- Whether the product keeps the Spectrum look (the Lily `adobe-spectrum`
  theme or a custom theme) or adopts another theme.
- Supported locales, including right-to-left languages, and input methods.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions that change the
work, in one batch.

1. Which screens or journeys are in scope, and which Spectrum
   implementation do they use?
2. Should the result keep the Spectrum appearance, including color scheme
   and the medium or large scale?
3. Which Lily binding should the result use?
4. Which locales, date systems, or number formats must keep working?
5. Which differences are acceptable, and how will we verify them?

## Method

### 1. Find the real Spectrum boundary

Start with manifests, lockfiles, and imports. Spectrum reaches a codebase
through the Provider, components, style props, icons, and CSS custom
properties. Adapt these read-only searches.

```sh
rg -n '@adobe/react-spectrum|@react-spectrum/|@spectrum-web-components/|@spectrum-css/|@spectrum-icons/'
rg -n '<Provider\b|defaultTheme|colorScheme=|scale=|<sp-theme\b'
rg -n 'onPress|isSelected|isDisabled|isOpen|onOpenChange|onSelectionChange|selectedKey'
rg -n 'UNSAFE_className|UNSAFE_style|size-[0-9]{2,4}|--spectrum-|\.spectrum-[A-Z]'
rg -n '<sp-[a-z-]+|overlay-trigger|sp-overlay|DialogTrigger|MenuTrigger|TooltipTrigger'
```

Treat matches as leads. Record each `Provider` and its `locale`, `theme`,
`colorScheme`, and `scale`. Nested providers can change locale or
disabled state for a subtree. Record `@react-aria` hooks used directly,
because they stay valid after Spectrum is removed.

### 2. Capture the journey before replacing it

Pick one complete journey and record the accessible name, role, state,
focus sequence, submitted data, and result. Include pointer, touch,
keyboard, and screen reader. React Spectrum normalizes press events across
input types, shows focus rings only for keyboard focus, and renders a
`DialogTrigger` of `type="popover"` as its `mobileType` (a modal or tray) on
small screens. Each of
these is visible to someone and needs a decision.

Write regression tests at the user boundary. Query by role and name.
Spectrum's generated class names are unstable, so tests that rely on them
will break regardless of Lily.

### 3. Map each Spectrum component to a Lily candidate

Verify each candidate against the selected binding's exports, types, and
rendered HTML.

- **Button and ActionButton** to Lily Button or IconButton. `onPress`
  becomes `onClick`; `isDisabled` becomes `disabled`; `variant` (accent,
  primary, secondary, negative) and `staticColor` become theme classes.
  Retest touch, because `onPress` cancels when the pointer leaves the target.
- **ActionGroup, ButtonGroup, and ToggleButton** to ActionGroup, ButtonGroup,
  ToggleButton, or ToggleGroup. Check selection mode and arrow-key movement.
- **TextField, TextArea, NumberField, and SearchField** to Field with
  TextInput, TextAreaInput, NumberInput, or SearchInput. Spectrum's
  `label`, `description`, and `errorMessage` map to Field's label,
  description, and error. Spectrum `onChange` passes the value, not an event.
  NumberField parses and formats by locale; Lily NumberInput is a native
  number input, so test decimal separators and units.
- **Checkbox, CheckboxGroup, RadioGroup, and Switch** to CheckboxInput,
  CheckboxGroup, RadioGroup, and SwitchButton. A Spectrum `Switch` with a
  `name` submits a value; Lily SwitchButton is a `role="switch"` button and
  does not.
- **Picker and ComboBox** to Select or a native select, and Combobox. Spectrum
  identifies items by `key` and reports `onSelectionChange(key)`. Preserve
  the key, not the visible text.
- **Dialog, AlertDialog, DialogTrigger, and DialogContainer** to Dialog and
  AlertDialog. Spectrum's `AlertDialog` renders its own buttons from
  `primaryActionLabel` and `cancelLabel`; Lily AlertDialog takes the actions
  as children.
- **MenuTrigger, ActionMenu, and Menu** to DropdownMenu or Menu.
  **TooltipTrigger and Tooltip** to Tooltip. **ContextualHelp** to
  ContextualHelp. Popover-type dialogs to Popover.
- **Tabs, Accordion, and Disclosure** to TabBar with TabPanel, AccordionList,
  and Collapsible or Details.
- **TableView and ListView** to DataTable or Table and a list composition.
  Spectrum virtualizes large collections and supports row selection and
  sorting through collection state; plan an adapter or keep pagination.
- **Toast** (`ToastQueue` with `ToastContainer`), **InlineAlert**,
  **StatusLight**, **Badge**, **Meter**, **ProgressBar**, and
  **ProgressCircle** to Toast or Sonner, Alert, StatusLight, Badge, Meter,
  ProgressBar, and ProgressCircle or ProgressSpinner.
- **Breadcrumbs, TagGroup, Avatar, Image, IllustratedMessage, and Divider**
  to BreadcrumbNav, TagGroup, Avatar, Image, EmptyState, and Separator.
- **DatePicker, DateRangePicker, Calendar, RangeCalendar, and TimeField** to
  DateInput, DateField, DateRange, CalendarRangePicker, and TimeInput. Spectrum
  date components use `@internationalized/date` values and support non-
  Gregorian calendars. Check every locale and calendar the product uses.

Gaps to flag: `Flex`, `Grid`, and `View` with style props are layout, not
components. Lily ships no layout or spacing utilities. Well, LabeledValue,
and some color components may need a native element or local adapter.

### 4. Rebuild composition and events

Spectrum composes through triggers and collections: a `DialogTrigger`
takes a trigger and a render function receiving `close`; a `Picker` takes
`Item` children with `key` props. In Lily the application owns the open
state and renders options directly. Lift each implicit state into a
variable with one owner.

Translate the naming conventions consistently: `isOpen` to `open`,
`isSelected` to `checked` or `pressed`, `isDisabled` to `disabled`,
`onPress` to `onClick`, and `onOpenChange` to the Lily `onChange` for open
state. Do not leave `is`-prefixed props spread onto Lily components; they
become unknown DOM attributes.

For Spectrum Web Components, `sp-*` elements render in shadow DOM inside an
`sp-theme`. Lily web components render in light DOM. Replace listeners on
`sp-` elements with listeners on the real control, and remove styling that
depended on `--spectrum-` properties inherited through `sp-theme`.

### 5. Work through a settings switch

The source uses a React Spectrum Switch.

```tsx
import { Switch } from "@adobe/react-spectrum"

type Props = { enabled: boolean; locked: boolean; onToggle: (v: boolean) => void }

export function EmailAlerts({ enabled, locked, onToggle }: Props) {
  return (
    <Switch isSelected={enabled} isDisabled={locked} onChange={onToggle}>
      Email alerts
    </Switch>
  )
}
```

Lily SwitchButton renders an empty `role="switch"` button and takes its
accessible name from `label`. Render the visible text separately and hide
it from the accessibility tree so the name is not announced twice, or name
the switch with `aria-labelledby` instead.

```tsx
import { SwitchButton } from "@lilydesignsystem/react-headless"

type Props = { enabled: boolean; locked: boolean; onToggle: (v: boolean) => void }

export function EmailAlerts({ enabled, locked, onToggle }: Props) {
  return (
    <div className="switch-row">
      <SwitchButton label="Email alerts" checked={enabled}
        disabled={locked} onChange={onToggle} />
      <span aria-hidden="true">Email alerts</span>
    </div>
  )
}
```

Spectrum's label is part of the hit target; in this version only the switch
is. Add a click handler on the visible text or style the row as the target
if the larger area matters. If the switch sat in a form with a `name`, add a
hidden input carrying the value, or use CheckboxInput. The label string
comes from the application's translations.

### 6. Transfer the Spectrum look

The Lily themes package includes an `adobe-spectrum` stylesheet
(`@lilydesignsystem/themes/adobe-spectrum.css`) that targets Lily class
hooks. It is an independent implementation; compare it with the product's
Spectrum version, color scheme, and scale before relying on it.

Map Spectrum tokens to Lily theme tokens in one table: `--spectrum-`
global and alias colors, the `size-` dimension scale used by style props,
font tokens, corner radius, and focus indicator. Replace `colorScheme` on
`Provider` or `sp-theme` with Lily's `data-theme` attribute or a light and
dark theme pair. The large scale for touch devices has no Lily switch;
decide whether to reproduce it with a media query in application CSS.

Replace `UNSAFE_className` and `UNSAFE_style` with ordinary class names on
Lily components, and replace style props on `Flex`, `Grid`, and `View` with
application CSS. Spectrum 2's `style` macro compiles at build time; remove
the macro and its bundler plugin only after the last use.

### 7. Replace icons and internationalization

Spectrum Workflow icons are React components with a `size` prop and an
optional `aria-label`. Keep the SVGs inside Lily controls or use Lily Icon,
and set an explicit label on icon-only controls. React Spectrum supplies
built-in translated strings for things like clear buttons and date segment
names; Lily takes visible and accessible text from the application, so add
those strings to the product's translation files. Test right-to-left
layouts, because Spectrum mirrored them automatically.

### 8. Verify and retire Spectrum

Run type checks, component tests, and browser tests after each slice.
Test keyboard, pointer, touch, screen readers, each locale, and each color
scheme. Compare screenshots, form payloads, focus traces, and announcements.

Search again for `@adobe/react-spectrum`, `@react-spectrum/`,
`@spectrum-web-components/`, `@spectrum-css/`, icon imports, `<sp-`
elements, and `--spectrum-` properties. Keep `@react-aria` packages only
where code still imports them directly. Remove the rest with the existing
package manager and confirm the production bundle no longer includes them.

## Output format

Deliver the change and its verification for an implementation, ordered
slices for a plan, or highest-impact gaps first for a review. Use one entry
per interaction.

```text
Interaction / entry point
Spectrum implementation, component, props, and evidence
Lily binding and component, native element, or adapter
Prop and callback translation, state owner
Token, scale, and locale transfer
Before and after checks, including touch, keyboard, and locale paths
Intentional differences, unresolved gaps, and rollback
```

## Ground rules

- Keep labels, translated strings, and error messages under application control.
- Preserve item keys and submitted values, not visible text.
- Use Lily APIs verified in the installed version; label proposed additions.
- Treat the Lily `adobe-spectrum` theme as a starting point, not proof of parity.
- Restrict changes to the requested scope and report untested locales.

## Self-check before answering

- Does each `is`-prefixed prop and `onPress` handler have a Lily equivalent?
- Do pickers and combo boxes still submit the same keys?
- Do dates, numbers, and right-to-left layouts behave as before in every locale?
- Does each dialog and popover restore focus on close?
- Do forms submit the same names and values, including switches?
- Which Spectrum, icon, and React Aria packages remain, and why?

## Common pitfalls

- Assuming Lily matches React Aria's press, focus-ring, and touch behavior
  without testing it.
- Losing translated strings that React Spectrum supplied internally.
- Mapping `Switch` to SwitchButton and losing the submitted value.
- Leaving style props or `UNSAFE_` props on Lily components.
- Replacing a virtualized TableView with a plain table that renders thousands of rows.
- Forgetting that a popover `DialogTrigger` changed form on small screens.

## Example prompt

> Replace the React Spectrum settings panel with Lily React. Keep the
> Spectrum look using the Lily adobe-spectrum theme, keep the French and
> Arabic locales working, and show that the switches, picker, and save
> dialog keep the same keyboard behavior and form payload. List any
> Spectrum component that still needs a local adapter.

## Learn more

- [React Spectrum](https://react-spectrum.adobe.com/) documents components, Provider, and style props.
- [Spectrum Web Components](https://opensource.adobe.com/spectrum-web-components/) documents the `sp-` elements.
- [Spectrum design system](https://spectrum.adobe.com/) describes tokens, color, and scale.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog and themes. Check them against the selected package.
- [[lily-design-system-react]] and [[lily-design-system-web-components]] cover the target bindings.
- [[ui-framework-from-react-aria-into-lily]] covers unstyled React Aria; [[ui-framework-from-base-ui-into-lily]] covers Base UI.
- [[accessibility-testing]], [[screen-reader-testing]], and [[visual-testing]] cover complementary checks.
