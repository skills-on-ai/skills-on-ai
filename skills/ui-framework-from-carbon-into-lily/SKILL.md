---
name: ui-framework-from-carbon-into-lily
description: Use when replacing IBM Carbon Design System components (@carbon/react, @carbon/web-components, cds- classes, Sass tokens, UI Shell) with Lily Design System headless components, or reviewing a partial Carbon-to-Lily conversion for behavior, accessibility, and styling parity. Differs from [[ui-framework-from-base-ui-into-lily]] because Carbon ships styled components, a Sass token system, and a product shell, so the work splits into behavior, theme, and layout. Use [[lily-design-system-react]] or [[lily-design-system-web-components]] for the target binding.
---

# UI Framework from Carbon into Lily

Replace IBM Carbon components with the smallest Lily Design System
composition that preserves what people can do. Carbon is a styled system:
`@carbon/react` components render `cds--` classes styled by `@carbon/styles`,
themed through Sass tokens and the `Theme` component, and arranged by the
2x Grid and UI Shell. Lily headless packages ship behavior and semantics
with no CSS. A Carbon conversion therefore has three separate tracks:
interaction behavior, visual theme, and page layout. Keep them apart.

For an implementation request, change the code and run the checks. For a
plan or review, use the same method to find decisions and missing evidence.
Keep routing, data access, the host framework, and the product's visual
identity stable unless changing them is in scope.

## Input required

- The Carbon packages and versions in use (`@carbon/react`, `@carbon/styles`,
  `@carbon/web-components`, `@carbon/icons-react`, `@carbon/ibm-products`, or
  the older `carbon-components-react` with `bx--` classes).
- The components, local wrappers, consumers, Sass entry points, and tests in scope.
- The target Lily binding and its installed version.
- Whether the product must keep the Carbon look (use the Lily `ibm-carbon`
  theme or a custom theme) or adopt another Lily theme.
- Supported browsers, input methods, languages, and rendering modes.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions that change the
work, in one batch.

1. Which screens or journeys are in scope, and does the UI Shell move too?
2. Should the result keep the Carbon appearance, and which Carbon theme
   (white, g10, g90, or g100) is the baseline?
3. Which Lily binding should the result use?
4. Which data tables, notifications, or product-specific (`@carbon/ibm-products`)
   components have external consumers or contracts?
5. Which differences are acceptable, and how will we verify them?

## Method

### 1. Find the real Carbon boundary

Start with manifests, lockfiles, Sass entry points, and imports. Carbon
reaches a codebase through components, Sass `@use` rules, class names in
hand-written markup, and icon packages. Adapt these read-only searches.

```sh
rg -n '@carbon/(react|styles|web-components|icons|themes|layout|ibm-products)|carbon-components'
rg -n "@use ['\"]@carbon" --glob '*.scss'
rg -n '\$(spacing|layer|text|interactive|background|border)-[a-z0-9-]+' --glob '*.scss'
rg -n 'cds--|bx--|<cds-|<bx-|prefix=|ClassPrefix'
rg -n '<(Theme|GlobalTheme|Layer|Grid|Column|Header|SideNav|HeaderGlobalBar)\b'
rg -n 'onRequestClose|onRequestSubmit|selectorPrimaryFocus|invalidText|labelText|itemToString'
```

Treat matches as leads. Record where `Theme` or `Layer` changes token
context, because a component nested in a `Layer` gets a different background
from the same markup elsewhere. Record any `ClassPrefix` or `$prefix`
override, because selectors in tests and analytics may depend on it.

### 2. Capture the journey before replacing it

Pick one complete journey and record the accessible name, role, state,
focus order, submitted data, and result. Carbon components carry behavior
that is easy to miss: `Modal` moves focus to the element matched by
`selectorPrimaryFocus`, `Dropdown` and `ComboBox` use Downshift for keyboard
handling, `InlineNotification` sets a live-region role by kind, and
`DataTable` manages sort and selection state through its render prop. Capture
these with keyboard, mouse, and screen reader before touching code.

Write regression tests at the user boundary. Query by role and name, not by
`cds--` classes. Keep a known Carbon defect as an explicit finding and agree
on the intended result before copying it.

### 3. Map each Carbon component to a Lily candidate

Verify each candidate against the selected binding's exports, type
declarations, and rendered HTML. The Lily comparison matrix marks many
Carbon equivalents, but a matching name does not prove matching behavior.

- **Button** (`kind`, `size`, `renderIcon`, `hasIconOnly`) to Lily Button or
  IconButton. Carbon `kind` values become application classes for the theme.
  An icon-only Carbon button gets its name from `iconDescription`; give the
  Lily control an explicit `label`. Links styled as buttons stay anchors.
- **Modal, ComposedModal, and danger modals** to Dialog, or AlertDialog for
  a confirmation of an irreversible action. Carbon builds the footer from
  `primaryButtonText` and `secondaryButtonText`; in Lily the application
  renders its own buttons. `passiveModal` maps to a Dialog with no actions.
- **TextInput, TextArea, NumberInput, PasswordInput, and Search** to Field
  with TextInput, TextAreaInput, NumberInput, PasswordInput, or SearchInput.
  `labelText`, `helperText`, and `invalidText` become Field's label,
  description, and error. Carbon's `warn` and `warnText` state has no direct
  Field prop; keep it as description text or a local adapter.
- **Checkbox and RadioButtonGroup** to CheckboxInput, CheckboxGroup, and
  RadioGroup. Carbon `Checkbox` calls `onChange(event, { checked, id })`;
  Lily callbacks receive the value. Rewrite the handler signature.
- **Toggle** to SwitchButton. Lily SwitchButton is a `role="switch"` button,
  not a form field, so a submitted value needs a hidden input or a
  CheckboxInput instead. Carbon's `labelA` and `labelB` state text is
  application content.
- **Select, Dropdown, ComboBox, and MultiSelect** to a native select or
  Select, Combobox, and MultiSelect. Carbon `Dropdown` reports
  `onChange({ selectedItem })` and formats with `itemToString`. Preserve the
  submitted ID and test two items with the same text.
- **Tabs, Accordion, and ContentSwitcher** to TabBar with TabPanel,
  AccordionList, and SegmentGroup or ToggleGroup. Check manual versus
  automatic activation, because Carbon `Tabs` supports both.
- **OverflowMenu, MenuButton, and Menu** to DropdownMenu or Menu.
  **Tooltip, Toggletip, and Popover** to Tooltip, ContextualHelp, and Popover.
  A Toggletip opens on click and holds interactive content; it is not a
  tooltip.
- **InlineNotification, ActionableNotification, and ToastNotification** to
  Notification, Alert, Toast, or Sonner. Match the live-region politeness
  and whether the message closes itself.
- **DataTable** to DataTable with its head, body, and row parts. Carbon's
  render prop supplies `getTableProps`, `getHeaderProps`, and selection
  helpers; move sorting, batch actions, and selection state into application
  code or a local adapter and test them explicitly.
- **Breadcrumb, Pagination, ProgressIndicator, and TreeView** to
  BreadcrumbNav, PaginationNav, StepList, and TreeList or TreeNav.
- **Tag, Tile, Loading, InlineLoading, ProgressBar, SkeletonText, CodeSnippet,
  CopyButton, DatePicker, and FileUploader** to Tag, Tile, Loading or
  ProgressSpinner, ProgressBar, Skeleton, CodeBlock, ClipboardCopyButton,
  DateInput or DateField, and FileUpload. Carbon `DatePicker` wraps
  flatpickr; check locale, range, and typed-date behavior.
- **UI Shell** (`Header`, `HeaderName`, `HeaderGlobalBar`, `SideNav`,
  `SkipToContent`) to Header, Sidebar or RailNav, NavigationMenu, and
  SkipLink. The shell is layout plus navigation; migrate it as its own slice.

Gaps to flag: Carbon `Grid`, `Column`, `Stack`, and `Layer` are layout and
token context, not components to replace one for one; Lily ships no layout
utilities. Use CSS grid in application styles. `@carbon/ibm-products`
patterns (side panels, tearsheets, and similar) need a composition of Lily
parts or a local adapter.

### 4. Rebuild composition and events

Carbon React components often take configuration props where Lily expects
children. Move headings, footer buttons, helper text, and empty states into
application markup. Translate callbacks: `onRequestClose` and
`onRequestSubmit` become the Dialog `onChange` plus the application's own
button handlers. Decide where veto logic lives, because a Carbon
`onRequestClose` can refuse to close by not changing `open`.

For `@carbon/web-components`, note that the custom elements use shadow DOM
and dispatch their own custom events. Lily web components render in light
DOM and forward native events from their inner elements. Replace
`cds-`-prefixed event listeners with listeners on the real control and
remove `::part` and shadow-specific styling.

### 5. Work through a destructive confirmation

The source opens a Carbon danger modal.

```tsx
import { Modal } from "@carbon/react"

type Props = { open: boolean; setOpen: (v: boolean) => void; onDelete: () => void }

export function DeleteProject({ open, setOpen, onDelete }: Props) {
  return (
    <Modal open={open} danger modalHeading="Delete project?"
      primaryButtonText="Delete" secondaryButtonText="Cancel"
      onRequestClose={() => setOpen(false)} onRequestSubmit={onDelete}>
      <p>All builds for this project will be removed.</p>
    </Modal>
  )
}
```

The Lily React version uses AlertDialog, whose `title` and `description`
props name and describe the `alertdialog`. The application renders and
orders the actions.

```tsx
import { AlertDialog, Button } from "@lilydesignsystem/react-headless"

type Props = { open: boolean; setOpen: (v: boolean) => void; onDelete: () => void }

export function DeleteProject({ open, setOpen, onDelete }: Props) {
  return (
    <AlertDialog open={open} onChange={setOpen} title="Delete project?"
      description="All builds for this project will be removed.">
      <Button onClick={() => setOpen(false)}>Cancel</Button>
      <Button className="danger" onClick={onDelete}>Delete</Button>
    </AlertDialog>
  )
}
```

Check four differences. Carbon keeps `Modal` mounted and toggles its
visibility, while Lily removes a closed dialog from the DOM, so state inside
it resets on close. Lily opens with `showModal()` and focuses the first
focusable element, so the action order decides initial focus; Carbon's
`danger` modal places focus by `selectorPrimaryFocus`. The visible strings
come from the application's translations. The `danger` class is an
application hook for the theme, not a Lily prop.

### 6. Transfer the Carbon look

Decide first whether to keep it. The Lily themes package includes an
`ibm-carbon` stylesheet (`@lilydesignsystem/themes/ibm-carbon.css`) that
targets Lily class hooks with Carbon-like tokens. It is an independent
implementation, so compare it with the product's Carbon theme rather than
assuming parity.

Map Carbon tokens to Lily theme tokens in one table: background and layer
tokens (`$background`, `$layer-01`), text tokens (`$text-primary`,
`$text-secondary`), `$interactive`, `$focus`, support colors, and the
`$spacing-` scale. Replace `Theme` and `GlobalTheme` zones with the Lily
`data-theme` attribute or scoped custom properties. Replace Carbon's
`@carbon/type` tokens with the theme's typography. Keep the Carbon square
corners, 2px focus outline, and productive versus expressive type choice
explicit if they matter to the product.

Remove `cds--` selectors from application CSS only after the matching
markup is gone. Test forced colors, 200% zoom, and the dark theme if g90 or
g100 was in use.

### 7. Replace icons and layout

`@carbon/icons-react` icons are React components with a `size` prop. Keep
them as plain SVG content inside Lily controls, or move to Lily Icon with
the same SVG source, and decide whether each icon is decorative or names the
control. Replace `Grid` and `Column` with CSS grid in application styles and
check every breakpoint the Carbon grid supplied.

### 8. Verify and retire Carbon

Run type checks, component tests, and browser tests after each slice. Test
keyboard, mouse, touch, screen readers, narrow screens, and every supported
theme. Compare screenshots, form payloads, focus traces, and notification
announcements.

Search again for `@carbon/` imports, `@use` rules, `cds--` and `bx--`
selectors, `<cds-` elements, and icon imports. When the last consumer is
gone, remove the packages with the existing package manager and confirm the
compiled CSS no longer contains Carbon styles.

## Output format

Deliver the change and its verification for an implementation, ordered
slices for a plan, or highest-impact gaps first for a review. Use one entry
per interaction.

```text
Interaction / entry point
Carbon component, props, and evidence
Lily binding and component, native element, or adapter
Callback translation and state owner
Token and layout transfer
Before and after checks, including keyboard and failure paths
Intentional differences, unresolved gaps, and rollback
```

## Ground rules

- Separate behavior, theme, and layout changes so each can be reviewed alone.
- Keep labels, helper text, and error messages under application control.
- Use Lily APIs verified in the installed version; label proposed additions.
- Treat the Lily `ibm-carbon` theme as a starting point, not proof of parity.
- Preserve externally consumed props, selectors, and form payloads, or
  migrate their callers in the same change.

## Self-check before answering

- Does every Carbon configuration prop now appear as markup or state somewhere?
- Do Carbon callbacks with event-plus-data signatures have rewritten handlers?
- Does each dialog focus the intended element and restore focus on close?
- Do notifications announce with the same politeness as before?
- Do the forms submit the same names and values, including switches?
- Which Carbon packages, Sass rules, and selectors remain, and why?

## Common pitfalls

- Treating a class rename as a migration while Carbon's Downshift keyboard
  behavior disappears.
- Losing `Layer` context and getting the wrong surface color on nested panels.
- Mapping Carbon `Toggle` to SwitchButton and losing the submitted value.
- Expecting Lily Dialog to stay mounted when closed, as Carbon `Modal` does.
- Leaving `cds--` selectors in tests, analytics, or global CSS.
- Replacing the 2x Grid with nothing because Lily has no layout utilities.

## Example prompt

> Replace the Carbon modal, data table filters, and notifications on the
> projects page with Lily React. Keep the Carbon g10 look using the Lily
> ibm-carbon theme, preserve the filter form payload, and show that keyboard
> users can confirm and cancel a delete. List any Carbon components that
> still need a local adapter.

## Learn more

- [Carbon Design System](https://carbondesignsystem.com/) documents components, tokens, and the UI Shell.
- [Carbon React Storybook](https://react.carbondesignsystem.com/) shows component props and examples.
- [Carbon themes](https://carbondesignsystem.com/elements/themes/overview/) explains the token model and themes.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog and themes. Check them against the selected package.
- [[lily-design-system-react]] and [[lily-design-system-web-components]] cover the target bindings.
- [[ui-framework-from-base-ui-into-lily]] covers headless primitives; [[ui-framework-from-material-ui-into-lily]] covers another styled system.
- [[accessibility-testing]], [[screen-reader-testing]], and [[visual-testing]] cover complementary checks.
