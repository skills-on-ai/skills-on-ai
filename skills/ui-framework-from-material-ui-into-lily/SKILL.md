---
name: ui-framework-from-material-ui-into-lily
description: Use when replacing Material UI (MUI) components, Emotion styling, the sx prop, a createTheme theme, or MUI X grids and pickers with Lily Design System in a React app, or reviewing such a conversion for behavior, accessibility, form data, and appearance. Distinct from [[ui-framework-from-base-ui-into-lily]] (unstyled primitives) and from [[ui-framework-from-chakra-ui-into-lily]] and [[ui-framework-from-mantine-into-lily]] (other styled React kits); this one handles what MUI bundles and Lily omits, such as a styling engine, Material Design visuals, and event signatures with a second value argument. Use [[lily-design-system-react]] for the target binding.
---

# UI Framework from Material UI into Lily

Replace Material UI components with the smallest Lily Design System
composition that preserves what people can do. MUI ships behavior,
markup, Material Design visuals, a theme object, and a CSS-in-JS engine
in one package. Lily's headless bindings ship behavior and semantic
markup only. Every conversion therefore splits into two jobs: rebuild
the interaction on Lily, and move the appearance into CSS that you own.

For an implementation request, change the code and run the checks. For
a plan or review, use the same method to identify decisions and missing
evidence. Keep React, routing, data access, and state management stable
unless changing them is in scope.

## Input required

- The MUI components in scope, local wrappers, consumers, styles, and tests.
- The resolved versions of `@mui/material`, `@mui/icons-material`,
  `@emotion/react`, `@emotion/styled`, and any `@mui/x-*` or
  `@mui/lab` packages, read from the lockfile.
- The theme source (`createTheme` options, overrides, and variants) and
  whether the current Material look must survive.
- The target Lily binding, usually `@lilydesignsystem/react-headless`,
  and its installed exports.
- Supported browsers, rendering mode (client, server, or streaming), and
  the production content security policy.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions, in one batch.

1. Which screens or journeys move first, and may MUI and Lily coexist meanwhile?
2. Must the Material Design appearance stay, or is a Lily theme or new brand part of the change?
3. Are MUI X Data Grid or date pickers in scope, or do they stay for now?
4. Which `.Mui*` class names, `data-testid` hooks, or theme values do tests, analytics, or other teams rely on?
5. Which differences, such as the ripple, floating labels, or animations, may be dropped?

## Method

### 1. Find the real dependency boundary

Start with manifests, lockfiles, imports, and re-exports. MUI is often
wrapped in a local design-system folder, so follow each wrapper to its
callers. Adapt these read-only searches to the source tree.

```sh
rg -n '@mui/(material|icons-material|lab|system|x-[a-z-]+)|@emotion/(react|styled|cache)|@pigment-css/'
rg -n 'ThemeProvider|createTheme|CssBaseline|GlobalStyles|StyledEngineProvider|AppRouterCacheProvider'
rg -n 'sx=\{|styled\(|slotProps|slots=|component=|disablePortal|keepMounted|TransitionComponent'
rg -n 'Mui[A-Z][A-Za-z]+-(root|input|label)|Mui-(disabled|focusVisible|error|checked|expanded|selected)'
rg -n 'theme\.(palette|spacing|breakpoints|typography|shape|zIndex)|useTheme\(|useMediaQuery\('
```

Record providers above the tree: `ThemeProvider`, `CssBaseline`, the
Emotion cache, localization providers for MUI X pickers, and any
`StyledEngineProvider injectFirst`. Each one supplies behavior or style
that the replacement must provide another way or deliberately drop.

### 2. Capture an interaction before replacing it

Pick one complete journey and record the accessible name, role, state,
focus order, submitted data, and result. MUI adds behavior that is easy
to lose without noticing:

- `TextField` generates IDs, links `helperText` through `aria-describedby`,
  sets `aria-invalid` from `error`, and hides the helper text when it
  swaps in an error message you pass.
- `Dialog` calls `onClose(event, reason)` with `"backdropClick"` or
  `"escapeKeyDown"`. Callers sometimes ignore one reason to block it.
- `Snackbar` closes after `autoHideDuration` and reports
  `"timeout"` or `"clickaway"` as the reason.
- `Select` (non-native) renders a listbox in a popover, not a native
  `select`, so type-ahead and mobile behavior differ.
- `keepMounted` on a `Modal` or `Drawer` keeps form state while hidden.

Write a regression test at the user boundary. Query by role and name,
never by `.MuiButton-root`.

### 3. Map each component to a Lily responsibility

Verify every name against the binding's exports before using it. The
Lily repository's `docs/migrating/material-ui.md` keeps a fuller table.

- **Button, IconButton, ButtonGroup.** Button, IconButton (its `label`
  becomes the accessible name), and ButtonGroup. `variant`, `color`,
  `size`, and `disableRipple` become CSS. A button with `href` is a link.
- **ToggleButton and ToggleButtonGroup.** ToggleButton and ToggleGroup,
  with `aria-pressed` state kept by the caller.
- **TextField.** Field wrapping TextInput, TextAreaInput (`multiline`),
  NumberInput, PasswordInput, or SearchInput. `helperText` becomes
  Field's `description`; `error` becomes Field's `error` plus
  `aria-invalid` on the input. Lily has no floating label.
- **Select and Autocomplete.** Select with native options for simple
  lists; Listbox, Combobox, or MultiSelect for custom or editable choice.
  Filtering and fetching stay in application code.
- **Checkbox, Radio, and Switch.** CheckboxInput, CheckboxGroup,
  RadioGroup with RadioInput, and SwitchButton. `FormControlLabel` is
  your own `label` element or the control's `label` prop.
- **Dialog and Drawer.** Dialog or AlertDialog (native `dialog`,
  `showModal()`), and Drawer, Sheet, or SlideOutDrawer. `Backdrop`
  becomes CSS on `::backdrop`.
- **Menu, Popover, and Tooltip.** DropdownMenu with Menu and MenuItem,
  Popover, and Tooltip. A list of page links is navigation, not a menu.
- **Snackbar and Alert.** Toast or Notification for transient messages,
  Alert for an inline status. `severity` maps to Alert's `type`.
- **Accordion and Tabs.** AccordionList with AccordionListItem, or a
  native `details`; TabBar, TabBarButton, and TabPanel.
- **Navigation and layout.** BreadcrumbNav, PaginationNav, StepList,
  Header, ToolBar, Card, Grid, FlexStack, and Container. `Box`,
  `Stack` spacing, and `Typography` variants become elements and CSS.
- **Data display.** Table family, DataTable, Badge, Tag (for `Chip`),
  Avatar, Separator, Skeleton, Progress, and ProgressSpinner.
- **MUI X.** Data Grid maps to DataTable markup plus Lily's separate
  data-grid helper package; pickers map to DateInput, TimeInput, or the
  date-time-picker helper. Treat each as its own slice.

Gaps include `Fab` positioning, `SpeedDial`, the ripple, transition
components (`Fade`, `Grow`, `Slide`, `Zoom`), and `useMediaQuery`.
Use plain CSS, a native element, or a small local adapter, and name the
test that would let you remove the adapter.

### 4. Translate state, events, and composition

MUI handlers often pass a DOM event first and the value second. Lily's
React headless components usually call `onChange(value)` with the new
value only. Rewrite each handler, not just its name.

- `Tabs`, `Slider`, and `ToggleButtonGroup` use `onChange(event, value)`.
- `Checkbox` and `Switch` use `onChange(event, checked)`.
- `Autocomplete` uses `onChange(event, value, reason)`.
- `Dialog` uses `onClose(event, reason)`; Lily Dialog calls
  `onChange(false)` with no reason. To block Escape, use
  `dismissible={false}`. A native modal dialog does not close on a
  backdrop click by default, so check whether the source relied on it.

Replace the `component` prop, `slots`, and `slotProps` with the right
element. Lily components spread remaining props onto one root element,
so a prop meant for an inner slot needs a different composition. Lily
renders modal content in the top layer rather than a portal, and Dialog
renders nothing while closed, so state formerly kept by `keepMounted`
must move to the owning component.

### 5. Work through a text field with helper and error text

This MUI source shows a common field. The `sx` margin uses theme
spacing.

```tsx
import TextField from "@mui/material/TextField"

type Props = { value: string; error?: string; onChange: (v: string) => void }

export function EmailField({ value, error, onChange }: Props) {
  return (
    <TextField id="email" label="Email" type="email" required value={value}
      onChange={(event) => onChange(event.target.value)}
      error={Boolean(error)} helperText={error ?? "We send receipts here"}
      fullWidth sx={{ mt: 2 }} />
  )
}
```

Here is a Lily React version. Field links its label with `htmlFor` and
renders the description and error with IDs derived from `inputId`.
The input itself must carry `aria-invalid` and `aria-describedby`.

```tsx
import { Field, TextInput } from "@lilydesignsystem/react-headless"

export function EmailField({ value, error, onChange }: Props) {
  return (
    <Field className="email-field" label="Email" required inputId="email"
      description="We send receipts here" error={error}>
      <TextInput id="email" type="email" required value={value}
        onChange={onChange}
        aria-invalid={error ? true : undefined}
        aria-describedby={error ? "email-desc email-error" : "email-desc"} />
    </Field>
  )
}
```

Omit TextInput's `label` here so the visible label names the input.
Lily shows the description and the error together, while the source
replaced one with the other; decide which you want and record it. Move
`sx={{ mt: 2 }}` into CSS, for example
`.email-field { margin-block-start: 1rem; }`, because the default MUI
spacing unit is 8px. Check the theme for a custom `spacing` value.
Test an empty submission, a typed correction, and screen reader output
for the error on both versions.

### 6. Transfer styling from the theme and Emotion

Export the resolved theme with `JSON.stringify(createTheme(options))`
in a scratch script, then map values into CSS custom properties. Lily
themes use tokens such as `--color-primary`, `--color-primary-content`,
`--color-base-100`, `--color-error`, and component tokens such as
`--lily-button-background` and `--lily-button-border-radius`. Check the
token names in the theme file you load.

- `palette.primary.main` and `contrastText` map to a primary colour
  and its content colour. Recheck contrast after any change.
- `theme.spacing`, `shape.borderRadius`, and `typography` variants
  become custom properties and element rules.
- `breakpoints` become media or container queries.
- `components.MuiButton.styleOverrides` become rules on `.button`.
- `sx` and `styled()` become class rules in your stylesheet or CSS module.
- If the app already sets `cssVariables: true`, the emitted `--mui-*`
  variables can bridge both systems during the migration.

Replace `.Mui-disabled`, `.Mui-checked`, `.Mui-error`, and
`.Mui-focusVisible` selectors with state from the real DOM:
`:disabled`, `:checked`, `[aria-checked="true"]`,
`[aria-invalid="true"]`, and `:focus-visible`. No Lily reference theme
is Material Design, so either keep a Material-like stylesheet of your own
or agree on a new theme. Keep `@mui/icons-material` icons if they are
still wanted, but mark decorative icons `aria-hidden` and give
icon-only buttons a `label`. Rebuild motion in CSS behind
`prefers-reduced-motion`.

### 7. Test overlays and feedback as a stack

Open a menu inside a dialog. Escape should close the menu first and the
dialog second. Tab must stay in the top modal, and closing it must
return focus to the opener. Queue two snackbars and confirm the Lily
toast pattern announces each once, stays long enough to read, and never
holds the only copy of an error. Check tooltips with keyboard focus and
hover.

### 8. Verify and retire the old dependency

Run type checks, component tests, and browser tests after each slice.
Exercise keyboard, pointer, touch, 200% zoom, forced colors, and the
supported browser engines. Compare screenshots, FormData, and focus
traces between builds.

Before removing `CssBaseline`, list what it set: box sizing, body
margin, background, and font. Recreate the parts you still need. Remove
the Emotion cache and server style extraction, Roboto font packages if
nothing else uses them, and any CSP nonce plumbing added only for Emotion
style tags. Then search again for `@mui/` and `@emotion/`, update the
manifest and lockfile with the existing package manager, and confirm a
clean build.

## Output format

For an implementation, deliver the change and summarize verification.
For a plan, order slices by dependency and risk. For a review, report
the highest-impact behavior gaps first. Use one entry per interaction.

```text
Interaction / entry point
MUI component, props, and theme or sx styles involved
Lily component, native element, or adapter
State owner, event signature change, and DOM target
Styling transfer: tokens, selectors, and removed MUI classes
Before and after checks, including keyboard and failure paths
Intentional differences, unresolved gaps, and rollback
```

## Ground rules

- Preserve externally consumed props, selectors, and form names, or migrate their callers together.
- Keep visible text, labels, and validation messages under application control.
- Use APIs verified in the installed Lily version. Label proposed additions.
- Separate behavior changes from visual changes so each can be reviewed.
- Report untested browsers, assistive technologies, and MUI X features explicitly.

## Self-check before answering

- Did every `onChange(event, value)` handler become a value handler without losing the value?
- Does every input that MUI marked invalid still expose `aria-invalid` and a linked message?
- Do Escape, backdrop clicks, and timeouts close the same layers as before, or is the difference recorded?
- Are all `sx`, `styled`, and theme override styles accounted for?
- Which `@mui` and `@emotion` packages remain, and who still imports them?

## Common pitfalls

- Passing `event.target.value` logic to a Lily handler that already receives the value.
- Dropping `aria-describedby` because MUI wired it automatically.
- Losing a hidden form's state because the Lily dialog unmounts when closed.
- Keeping `.MuiButton-root` selectors in tests or CSS after the class disappears.
- Removing `CssBaseline` and getting different margins and fonts across the page.
- Assuming a Lily reference theme reproduces Material Design.

## Example prompt

> Replace the MUI sign-up form and its confirmation dialog with Lily in
> our React app. Keep the current colours and spacing from our
> createTheme options, preserve the submitted fields, and show that
> keyboard users get the same error messages and focus return. Leave the
> MUI X Data Grid for a later slice.

## Learn more

- [Material UI documentation](https://mui.com/material-ui/) covers components, the `sx` prop, and theming.
- [Material UI theming](https://mui.com/material-ui/customization/theming/) and [CSS theme variables](https://mui.com/material-ui/customization/css-theme-variables/overview/) explain the theme object you will translate.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog and themes. Check them against the installed package.
- [[lily-design-system-react]] covers the target binding.
- [[ui-framework-from-base-ui-into-lily]], [[ui-framework-from-chakra-ui-into-lily]], [[ui-framework-from-mantine-into-lily]], and [[ui-framework-from-ant-design-into-lily]] cover related sources.
- [[accessibility-testing]], [[screen-reader-testing]], and [[visual-testing]] cover complementary checks.
