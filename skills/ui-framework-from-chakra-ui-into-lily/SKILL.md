---
name: ui-framework-from-chakra-ui-into-lily
description: Use when replacing Chakra UI (v2 or v3) components, style props, recipes, or a ChakraProvider theme with Lily Design System in a React app, or reviewing such a conversion for behavior, accessibility, form data, and appearance. Distinct from [[ui-framework-from-ark-ui-into-lily]] (the unstyled Ark UI layer that Chakra v3 builds on), [[ui-framework-from-material-ui-into-lily]] and [[ui-framework-from-mantine-into-lily]] (other styled React kits), and [[ui-framework-from-base-ui-into-lily]] (unstyled primitives); this one covers style props, Chakra's two major API generations, and its details-object callbacks. Use [[lily-design-system-react]] for the target binding.
---

# UI Framework from Chakra UI into Lily

Replace Chakra UI components with the smallest Lily Design System
composition that preserves what people can do. Chakra puts styling in
props (`p`, `bg`, `colorPalette`, `_hover`), compiles them through
Emotion, and draws its look from a theme or system configuration. Lily's
headless bindings render semantic markup with base classes and no CSS.
The conversion moves behavior onto Lily components and moves every style
prop into a stylesheet that you own.

For an implementation request, change the code and run the checks. For
a plan or review, use the same method to identify decisions and missing
evidence. Keep React, routing, data access, and state management stable
unless changing them is in scope.

## Input required

- The Chakra components in scope, local wrappers, consumers, and tests.
- The resolved `@chakra-ui/react` version from the lockfile. Version 2
  and version 3 have different component APIs, so name the major version
  before mapping anything.
- The theme source: `extendTheme` (v2) or `createSystem` with
  `defineConfig`, recipes, and slot recipes (v3), plus semantic tokens
  and colour-mode setup.
- Snippet files copied into the repository (v3 projects often keep them
  under `components/ui`), such as the provider, toaster, and colour mode.
- The target Lily binding, usually `@lilydesignsystem/react-headless`,
  and its installed exports.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions, in one batch.

1. Which screens or journeys move first, and may Chakra and Lily coexist meanwhile?
2. Must the current Chakra look stay, or is a Lily theme or new brand part of the change?
3. Is dark mode in scope, and what switches it today?
4. Which props, test IDs, or `data-*` selectors do tests or other teams rely on?
5. Which differences, such as animations or responsive prop values, may be simplified?

## Method

### 1. Find the real dependency boundary

Start with manifests, lockfiles, imports, and re-exports. Treat files in
`components/ui` as source code you own: they wrap Chakra and may add
behavior. Adapt these read-only searches to the source tree.

```sh
rg -n '@chakra-ui/|@emotion/(react|styled)|framer-motion|next-themes|@ark-ui/'
rg -n 'ChakraProvider|extendTheme|createSystem|defineConfig|defineRecipe|defineSlotRecipe|useRecipe'
rg -n 'useDisclosure|useColorMode|useBreakpointValue|useToast|toaster\.create|createToaster'
rg -n 'onOpenChange|onCheckedChange|onValueChange|isOpen|isInvalid|asChild|Portal'
rg -n '_(hover|focus|focusVisible|disabled|dark|invalid)=|colorPalette=|colorScheme=|data-(scope|part|state)'
```

Record what lives above the tree: `ChakraProvider`, the colour-mode
provider, the toaster mounted once near the root, and any `Portal`
container. Each supplies behavior or style that the replacement must
provide another way or deliberately drop.

### 2. Capture an interaction before replacing it

Pick one complete journey and record the accessible name, role, state,
focus order, submitted data, and result. Chakra adds behavior that is
easy to lose:

- v3 overlays come from Ark UI and Zag.js state machines. They set
  `data-state`, return focus, and honour props such as `closeOnEscape`,
  `closeOnInteractOutside`, `initialFocusEl`, and `finalFocusEl`.
- v2 `Modal` uses `isOpen` and `onClose`, with `initialFocusRef` and
  `finalFocusRef` for focus control.
- `Field.Root invalid` (v3) or `FormControl isInvalid` (v2) sets
  `aria-invalid` on the input and links helper and error text.
- `toaster.create` (v3) or `useToast` (v2) shows messages imperatively,
  with durations, placement, and sometimes a promise state.

Write a regression test at the user boundary. Query by role and name,
never by Chakra class names or generated IDs.

### 3. Map each component to a Lily responsibility

Verify every name against the binding's exports before using it. The
Lily repository's `docs/migrating/chakra-ui.md` keeps a fuller table.

- **Button and IconButton.** Button and IconButton. `colorPalette` or
  `colorScheme`, `variant`, and `size` become CSS. `loading` becomes your
  own busy text plus `aria-busy`.
- **Toggle, ToggleGroup, and SegmentGroup.** ToggleButton, ToggleGroup,
  and SegmentGroup with SegmentGroupItem.
- **Field, Input, and Textarea.** Field with TextInput or TextAreaInput.
  HelperText becomes Field's `description` or a Hint; ErrorText becomes
  Field's `error` or an ErrorMessage. Fieldset maps to Fieldset.
- **Checkbox, RadioGroup, and Switch.** CheckboxInput, CheckboxGroup,
  RadioGroup with RadioInput, and SwitchButton.
- **NativeSelect, Select, and Combobox.** Select for a native list,
  Listbox for a custom popup list, and Combobox or MultiSelect for typed
  or multiple choice. Chakra v3 collections (`createListCollection`)
  become plain option arrays in your code.
- **NumberInput, PinInput, Slider, and FileUpload.** NumberInput,
  PinInputDiv, Slider or RangeFieldset, and FileUpload.
- **Dialog and Drawer.** Dialog or AlertDialog, and Drawer or Sheet.
  Backdrop, Positioner, and Portal parts disappear because the native
  `dialog` uses the top layer.
- **Menu, Popover, HoverCard, and Tooltip.** DropdownMenu with Menu and
  MenuItem, ContextMenu, Popover, HoverCard, and Tooltip.
- **Toaster and Alert.** Toast or Notification rendered from your state,
  and Alert for an inline status. Alert's `status` maps to `type`.
- **Accordion, Collapsible, and Tabs.** AccordionList with
  AccordionListItem, Collapsible or a native `details`, and TabBar,
  TabBarButton, and TabPanel.
- **Display and layout.** Badge, Tag, StatusLight, Avatar, Card,
  Separator, Table family, Skeleton, Progress, Statistic, Grid, FlexStack,
  Container, Headline, Kbd, Code, and ScreenReaderSpan.

Gaps include `Box`, `chakra()` factories, `Show`, `ClientOnly`, colour
mode hooks, and animation props. Use elements with classes, CSS media
queries, and a small local hook where needed.

### 4. Translate state, events, and composition

Chakra v3 callbacks receive a details object. Lily's React headless
components usually call `onChange(value)` with the value only.

- `onOpenChange={(e) => setOpen(e.open)}` becomes
  `onChange={setOpen}` on Dialog, AlertDialog, Drawer, or DropdownMenu.
- `onCheckedChange={(e) => setOn(e.checked)}` becomes
  `onChange={setOn}` on CheckboxInput or SwitchButton. A checkbox in v3
  can report `"indeterminate"`; handle that state explicitly.
- `onValueChange={(e) => setValue(e.value)}` on Select, Slider, or
  RadioGroup returns arrays or strings depending on the component; read
  the Lily component's `onChange` type before rewriting.
- v2 `useDisclosure` returns `isOpen`, `onOpen`, and `onClose`. Plain
  `useState` is enough on the Lily side.

Replace `asChild` with the element you need. A Lily trigger that renders
its own button takes content, not another button. Remove `Portal`: Lily
dialogs use the native top layer and popovers use the Popover API. Lily
Dialog and AlertDialog render nothing while closed, so state formerly
kept by `lazyMount` or `unmountOnExit` choices must live in the owner.

### 5. Work through a confirmation dialog

This Chakra v3 source asks before a destructive action.

```tsx
import { Button, Dialog, Portal } from "@chakra-ui/react"

type Props = { open: boolean; onOpenChange: (open: boolean) => void; onDelete: () => void }

export function DeleteDialog({ open, onOpenChange, onDelete }: Props) {
  return (
    <Dialog.Root role="alertdialog" open={open} onOpenChange={(e) => onOpenChange(e.open)}>
      <Portal>
        <Dialog.Backdrop />
        <Dialog.Positioner>
          <Dialog.Content>
            <Dialog.Header><Dialog.Title>Delete project?</Dialog.Title></Dialog.Header>
            <Dialog.Body>This removes every task in the project.</Dialog.Body>
            <Dialog.Footer>
              <Dialog.ActionTrigger asChild><Button variant="outline">Cancel</Button></Dialog.ActionTrigger>
              <Button colorPalette="red" onClick={onDelete}>Delete</Button>
            </Dialog.Footer>
          </Dialog.Content>
        </Dialog.Positioner>
      </Portal>
    </Dialog.Root>
  )
}
```

Here is a Lily React version. AlertDialog renders a native `dialog` with
`role="alertdialog"`, opens it with `showModal()`, names it from
`title`, describes it from `description`, and calls `onChange(false)`
on Escape.

```tsx
import { AlertDialog, Button } from "@lilydesignsystem/react-headless"

export function DeleteDialog({ open, onOpenChange, onDelete }: Props) {
  return (
    <AlertDialog open={open} onChange={onOpenChange}
      title="Delete project?" description="This removes every task in the project.">
      <Button onClick={() => onOpenChange(false)}>Cancel</Button>
      <Button className="danger" onClick={onDelete}>Delete</Button>
    </AlertDialog>
  )
}
```

Lily focuses the first focusable element, so Cancel comes first and
receives focus, which suits a destructive confirmation. Focus returns to
the opener when the dialog closes. Lily renders the title as text in a
paragraph, not a heading; add a heading inside the children if the page
outline needs one. `colorPalette="red"` becomes a `.danger` rule in your
CSS, and the button's words must say what it does. Test Escape, Cancel,
Delete, and a parent that keeps `open` true after a failed delete.

### 6. Transfer styling from style props and the theme

List every style prop and pseudo prop in the converted files, then move
them into class rules. Chakra's responsive values (`{ base: 2, md: 4 }`
or arrays) become media or container queries, and `_hover`, `_focusVisible`,
`_disabled`, `_invalid`, and `_dark` become selectors.

Export tokens from the theme or system configuration and map them into
CSS custom properties. Lily themes use tokens such as `--color-primary`,
`--color-primary-content`, `--color-base-100`, `--color-error`, and
component tokens such as `--lily-button-background`. Check the names in
the theme file you load.

- `colors` and `semanticTokens` map to colour tokens. Semantic tokens
  with light and dark values map well to `light-dark()` or a
  `[data-theme]` override.
- `spacing`, `radii`, `fontSizes`, and `shadows` become custom
  properties used in your rules.
- Recipes and slot recipes become component rules on Lily's base classes,
  such as `.button`, `.dialog`, and `.field`. A recipe variant becomes a
  modifier class you add, and each variant needs a written reason.
- Chakra's `data-state="open"` or `data-checked` selectors become rules
  on the real Lily DOM: `dialog[open]`, `:checked`,
  `[aria-checked="true"]`, `[aria-expanded="true"]`, and
  `[aria-invalid="true"]`.

Replace `useColorMode` or `next-themes` wiring with your own theme
switch, or Lily's ThemeSelect if it fits. Icons from `@chakra-ui/icons`
(v2) or `react-icons` can stay; mark decorative ones `aria-hidden` and
give icon-only buttons a `label`. Rebuild motion in CSS behind
`prefers-reduced-motion`.

### 7. Test overlays and feedback as a stack

Open a menu inside a dialog. Escape should close the menu first and the
dialog second. Tab must stay in the top modal. Replace each
`toaster.create` call with state that renders a Toast, and confirm the
message is announced once, stays long enough to read, and is never the
only copy of an error.

### 8. Verify and retire the old dependency

Run type checks, component tests, and browser tests after each slice.
Exercise keyboard, pointer, touch, 200% zoom, forced colors, dark mode,
and the supported browser engines. Compare screenshots, FormData, and
focus traces between builds.

Chakra's provider applies global styles, such as body font, background,
and box sizing. List them before removing `ChakraProvider` and recreate
the parts you need. Delete unused snippet files, the toaster mount, and
colour-mode scripts. Search again for `@chakra-ui/`, `@emotion/`, and
`framer-motion`; remove a dependency only when nothing else imports it.
Update the manifest and lockfile with the existing package manager and
confirm a clean build.

## Output format

For an implementation, deliver the change and summarize verification.
For a plan, order slices by dependency and risk. For a review, report
the highest-impact behavior gaps first. Use one entry per interaction.

```text
Interaction / entry point
Chakra version, components, and style props or recipes involved
Lily component, native element, or adapter
State owner, callback translation, and DOM target
Styling transfer: tokens, selectors, and removed props
Before and after checks, including keyboard and failure paths
Intentional differences, unresolved gaps, and rollback
```

## Ground rules

- Identify the Chakra major version before mapping any component.
- Preserve externally consumed props, selectors, and form names, or migrate their callers together.
- Keep visible text, labels, and validation messages under application control.
- Use APIs verified in the installed Lily version. Label proposed additions.
- Report untested browsers, colour modes, and assistive technologies explicitly.

## Self-check before answering

- Did every details-object callback become a value callback without losing state such as indeterminate?
- Are all style props, pseudo props, and responsive values accounted for in CSS?
- Does each overlay close, trap focus, and return focus as before?
- Does dark mode still work without Chakra's colour-mode provider?
- Which `@chakra-ui`, `@emotion`, and `framer-motion` imports remain, and who needs them?

## Common pitfalls

- Applying v3 patterns to a v2 codebase, or the reverse.
- Reading `e.open` or `e.checked` from a Lily callback that already passes the value.
- Wrapping a Lily trigger around another button, as `asChild` once allowed.
- Deleting a snippet in `components/ui` that still adds behavior to other screens.
- Losing global styles when `ChakraProvider` goes.
- Translating every recipe variant into a class without checking which ones are used.

## Example prompt

> Replace our Chakra v3 project settings page, its delete confirmation,
> and its toasts with Lily in the existing React app. Keep the current
> brand colours from our system config, support dark mode, and show that
> keyboard users can cancel the deletion and hear the success message.

## Learn more

- [Chakra UI documentation](https://chakra-ui.com/docs/get-started/installation) covers components, style props, and theming.
- [Chakra UI theming](https://chakra-ui.com/docs/theming/overview) explains tokens, semantic tokens, and recipes.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog and themes. Check them against the installed package.
- [[lily-design-system-react]] covers the target binding.
- [[ui-framework-from-ark-ui-into-lily]], [[ui-framework-from-base-ui-into-lily]], [[ui-framework-from-material-ui-into-lily]], and [[ui-framework-from-mantine-into-lily]] cover related sources.
- [[accessibility-testing]], [[screen-reader-testing]], and [[visual-testing]] cover complementary checks.
