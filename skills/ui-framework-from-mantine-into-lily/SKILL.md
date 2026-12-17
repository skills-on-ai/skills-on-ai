---
name: ui-framework-from-mantine-into-lily
description: Use when replacing Mantine components, MantineProvider theming, the Styles API, style props, or Mantine extensions such as notifications and modals with Lily Design System in a React app, or reviewing such a conversion for behavior, accessibility, form data, and appearance. Distinct from [[ui-framework-from-material-ui-into-lily]] and [[ui-framework-from-chakra-ui-into-lily]] (other styled React kits) and [[ui-framework-from-base-ui-into-lily]] (unstyled primitives); this one covers Mantine's CSS modules and data attributes, its form library, and deciding which framework-neutral Mantine hooks may stay. Use [[lily-design-system-react]] for the target binding.
---

# UI Framework from Mantine into Lily

Replace Mantine components with the smallest Lily Design System
composition that preserves what people can do. Mantine ships styled
components, a global stylesheet, a theme object, style props, and a set
of extension packages. Lily's headless bindings render semantic markup
with base classes and no CSS. The conversion moves behavior onto Lily
components, moves appearance into CSS you own, and decides package by
package what leaves and what stays.

For an implementation request, change the code and run the checks. For
a plan or review, use the same method to identify decisions and missing
evidence. Keep React, routing, data access, and state management stable
unless changing them is in scope.

## Input required

- The Mantine components in scope, local wrappers, consumers, and tests.
- The resolved versions of `@mantine/core`, `@mantine/hooks`, and every
  other `@mantine/*` package in the lockfile. Version 7 replaced the
  older Emotion styling with CSS modules, so confirm the major version.
- The theme source: `createTheme` options, component defaults set with
  `Component.extend`, global CSS, and any `postcss-preset-mantine` setup.
- The target Lily binding, usually `@lilydesignsystem/react-headless`,
  and its installed exports.
- Supported browsers, rendering mode, and colour-scheme requirements.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions, in one batch.

1. Which screens or journeys move first, and may Mantine and Lily coexist meanwhile?
2. Must the current Mantine look stay, or is a Lily theme or new brand part of the change?
3. Should `@mantine/hooks` and `@mantine/form` stay, since they do not render components?
4. Which extensions, such as dates, dropzone, spotlight, charts, or the rich text editor, are in scope?
5. Which class names, `data-*` selectors, or test IDs do tests or other teams rely on?

## Method

### 1. Find the real dependency boundary

Start with manifests, lockfiles, imports, and re-exports. Adapt these
read-only searches to the source tree.

```sh
rg -n '@mantine/[a-z-]+|postcss-preset-mantine|@tabler/icons-react'
rg -n 'MantineProvider|createTheme|ColorSchemeScript|useMantineColorScheme|\.extend\('
rg -n 'useForm|getInputProps|form\.key|form\.onSubmit|notifications\.show|modals\.open'
rg -n 'classNames=\{|styles=\{|unstyled|vars=|component=|renderRoot|withinPortal|keepMounted'
rg -n 'data-(disabled|error|checked|active|variant|size)|--mantine-|light-dark\(|@mixin'
```

Record what lives above the tree: `MantineProvider`, `ColorSchemeScript`
in the document head, `Notifications` and `ModalsProvider` mounts, and
the `@mantine/core/styles.css` import. Each supplies behavior or style
that the replacement must provide another way or deliberately drop.

Separate the packages by role. `@mantine/hooks` (for example
`useDisclosure` and `useMediaQuery`) and `@mantine/form` manage state and
do not render Mantine components. Check their peer dependencies in the
installed version; if they need only React, they may stay after the
visual components go. Agree that decision before rewriting form logic.

### 2. Capture an interaction before replacing it

Pick one complete journey and record the accessible name, role, state,
focus order, submitted data, and result. Mantine adds behavior that is
easy to lose:

- `Modal` and `Drawer` trap focus, return focus, lock scrolling, and
  honour `closeOnEscape`, `closeOnClickOutside`, and `returnFocus`.
- Inputs wrapped by `Input.Wrapper` link `label`, `description`, and
  `error`, and set `aria-invalid` when `error` is set.
- `Select` and `MultiSelect` render a custom combobox with `searchable`,
  `clearable`, and `nothingFoundMessage`, and call
  `onChange(value, option)` with `null` when cleared.
- `notifications.show` and `modals.openConfirmModal` are imperative and
  rely on providers mounted near the root.

Write a regression test at the user boundary. Query by role and name,
never by `.mantine-*` class names.

### 3. Map each component to a Lily responsibility

Verify every name against the binding's exports before using it.

- **Button, ActionIcon, and CloseButton.** Button and IconButton. `variant`,
  `color`, `size`, and `radius` become CSS. `loading` becomes busy text
  plus `aria-busy`.
- **Inputs.** TextInput, PasswordInput, NumberInput, TextAreaInput (for
  `Textarea` and `JsonInput`), ColorInput, FileInput, and PinInputDiv,
  inside a Field. `description` becomes Field's `description` and
  `error` becomes Field's `error`. `withAsterisk` maps to Field's
  `required`, which adds a hidden-from-assistive-technology asterisk.
- **Choice controls.** Checkbox to CheckboxInput or CheckboxGroup,
  Radio.Group to RadioGroup with RadioInput, Switch to SwitchButton,
  SegmentedControl to SegmentGroup, Chip to ToggleButton or Tag, and
  Rating to FiveStarRatingRadioGroup.
- **Select family.** NativeSelect and simple `Select` to Select;
  searchable `Select`, `Autocomplete`, and `Combobox` to Combobox;
  MultiSelect to MultiSelect; TagsInput to TagInputDiv.
- **Overlays.** Modal to Dialog or AlertDialog, Drawer to Drawer or
  Sheet, Popover to Popover, HoverCard to HoverCard, Tooltip to Tooltip,
  and Menu to DropdownMenu with Menu and MenuItem. Mantine's floating,
  non-modal `Dialog` maps to Lily Dialog with `modal={false}` or to a
  Popover.
- **Feedback.** Notification and `@mantine/notifications` to Toast or
  Notification, Alert to Alert, Loader to ProgressSpinner or Loading,
  Progress to Progress or ProgressBar, RingProgress to ProgressCircle,
  and Skeleton to Skeleton.
- **Disclosure and navigation.** Accordion to AccordionList, Collapse
  and Spoiler to Collapsible or ShowMore, Tabs to TabBar, TabBarButton,
  and TabPanel, Breadcrumbs to BreadcrumbNav, Pagination to
  PaginationNav, Stepper to StepList, Burger to HamburgerMenu, and
  AppShell to GrailLayout.
- **Display and layout.** Card and Paper to Card, Badge and Indicator to
  Badge, Avatar to Avatar or AvatarGroup, Table to the Table family,
  Timeline to TimelineList, Kbd, Code, Mark, Blockquote, Divider to
  Separator, Stack and Group to FlexStack, Grid and SimpleGrid to Grid,
  Container to Container, ScrollArea to ScrollArea, Affix to Affix,
  CopyButton to ClipboardCopyButton, and VisuallyHidden to
  ScreenReaderSpan.
- **Extensions.** `@mantine/dates` inputs to DateInput, TimeInput, or
  the date-time-picker helper; `@mantine/dropzone` to FileUpload;
  `@mantine/spotlight` to Command; `@mantine/carousel` to Carousel.
  Treat charts and the rich text editor as separate slices.

Gaps include `Box`, `Overlay`, `LoadingOverlay`, `Transition`, and
`ThemeIcon`. Use elements with classes, a `Loading` region with
`aria-busy` on the busy area, and CSS transitions.

### 4. Translate state, events, and composition

Mantine passes values in different shapes. Lily's React headless
components usually call `onChange(value)` with the value only.

- `TextInput`, `Checkbox`, and `Switch` pass a change event. Replace
  `event.currentTarget.value` or `.checked` reads with the value.
- `Select` passes `(value, option)` and `null` when cleared. Lily Select
  passes a string, so map an empty option to the old `null` deliberately.
- `Tabs` and `SegmentedControl` pass the new value.
- `Modal` uses `opened` and `onClose`; Lily Dialog uses `open` and
  `onChange(false)`. `useDisclosure` can keep driving both.

Replace the polymorphic `component` prop and `renderRoot` with the right
element, such as an anchor for navigation. Remove `withinPortal` and
`portalProps`: Lily dialogs use the native top layer and popovers use
the Popover API. Lily Dialog renders nothing while closed, so state kept
by `keepMounted` must move to the owner.

### 5. Work through a form built with @mantine/form

This Mantine source uses an uncontrolled form with a validator.

```tsx
import { Button, Checkbox, TextInput } from "@mantine/core"
import { useForm } from "@mantine/form"

type Values = { email: string; terms: boolean }

export function SignupForm({ onSave }: { onSave: (v: Values) => void }) {
  const form = useForm<Values>({
    mode: "uncontrolled",
    initialValues: { email: "", terms: false },
    validate: { email: (v) => (/^\S+@\S+$/.test(v) ? null : "Enter an email address") },
  })
  return (
    <form onSubmit={form.onSubmit(onSave)}>
      <TextInput label="Email" withAsterisk key={form.key("email")} {...form.getInputProps("email")} />
      <Checkbox mt="md" label="I accept the terms" key={form.key("terms")}
        {...form.getInputProps("terms", { type: "checkbox" })} />
      <Button type="submit" mt="md">Sign up</Button>
    </form>
  )
}
```

Here is a Lily React version with local state. Lily Form prevents the
default submission before calling `onSubmit`, and `noValidate` keeps
browser validation from preempting the custom message, as before.

```tsx
import { useState } from "react"
import { Button, CheckboxInput, Field, Form, TextInput } from "@lilydesignsystem/react-headless"

export function SignupForm({ onSave }: { onSave: (v: Values) => void }) {
  const [email, setEmail] = useState("")
  const [terms, setTerms] = useState(false)
  const [error, setError] = useState<string>()
  return (
    <Form label="Sign up" noValidate onSubmit={() => {
      const message = /^\S+@\S+$/.test(email) ? undefined : "Enter an email address"
      setError(message)
      if (message) document.getElementById("signup-email")?.focus()
      else onSave({ email, terms })
    }}>
      <Field label="Email" required inputId="signup-email" error={error}>
        <TextInput id="signup-email" name="email" type="email" value={email} onChange={setEmail}
          aria-invalid={error ? true : undefined}
          aria-describedby={error ? "signup-email-error" : undefined} />
      </Field>
      <label className="checkbox-label">
        <CheckboxInput name="terms" value="yes" checked={terms} onChange={setTerms} />
        I accept the terms
      </label>
      <Button type="submit">Sign up</Button>
    </Form>
  )
}
```

Field derives the error element's ID from `inputId` as
`signup-email-error`. The wrapping `label` names the checkbox, so its
`label` prop is omitted. Lily Form needs an accessible `label`, which
makes the form a named landmark; confirm that suits the page. Mantine's
`mt="md"` margins become CSS on `.field` and `.checkbox-label`. If the
team keeps `@mantine/form`, spread its values into Lily props by hand
rather than with `getInputProps`, because its event and prop names
target Mantine inputs. Compare FormData from both versions, including
the unchecked terms box, which a native form omits.

### 6. Transfer styling from the theme and Styles API

Mantine exposes its theme as CSS variables such as
`--mantine-color-blue-6`, `--mantine-spacing-md`, and
`--mantine-radius-sm`. Read the computed values in a running page, then
map them into the tokens your Lily theme uses, such as `--color-primary`,
`--color-primary-content`, `--color-base-100`, `--color-error`, and
`--lily-button-border-radius`. Check the names in the theme file you
load.

- `primaryColor` and its shade become the primary colour and content
  colour. Recheck contrast after any change.
- `spacing`, `radius`, `fontSizes`, and `headings` become custom
  properties and element rules.
- `classNames` and `styles` on inner parts (`root`, `input`, `label`,
  `error`) become rules on the Lily element or its descendants. Lily
  has fewer named parts, so inspect the rendered DOM first.
- CSS modules that use `@mixin hover`, `@mixin dark`, `rem()`, or
  `light-dark()` need plain CSS equivalents once `postcss-preset-mantine`
  goes.
- `data-disabled`, `data-error`, `data-checked`, and `data-variant`
  selectors become `:disabled`, `[aria-invalid="true"]`, `:checked`,
  `[aria-checked="true"]`, and your own modifier classes.

Replace `useMantineColorScheme` and `ColorSchemeScript` with your own
theme switch, or Lily's ThemeSelect if it fits, and keep the script that
prevents a flash of the wrong scheme. Icons such as `@tabler/icons-react`
can stay; mark decorative ones `aria-hidden` and give icon-only buttons
a `label`. Rebuild motion in CSS behind `prefers-reduced-motion`.

### 7. Test overlays and feedback as a stack

Open a menu inside a modal. Escape should close the menu first and the
modal second. Tab must stay in the top modal, and closing it must return
focus to the opener. Replace each `notifications.show` and
`modals.openConfirmModal` call with state that renders a Toast or an
AlertDialog, and confirm messages are announced once and never hold the
only copy of an error.

### 8. Verify and retire the old dependency

Run type checks, component tests, and browser tests after each slice.
Exercise keyboard, pointer, touch, 200% zoom, forced colors, both colour
schemes, and the supported browser engines. Compare screenshots,
FormData, and focus traces between builds.

The Mantine stylesheet sets global rules, such as body font, colour, and
box sizing. List them before removing `@mantine/core/styles.css` and
recreate the parts you need. Remove provider mounts, the PostCSS preset,
and extension stylesheets. Search again for `@mantine/`; keep only the
packages the team agreed to retain. Update the manifest and lockfile with
the existing package manager and confirm a clean build.

## Output format

For an implementation, deliver the change and summarize verification.
For a plan, order slices by dependency and risk. For a review, report
the highest-impact behavior gaps first. Use one entry per interaction.

```text
Interaction / entry point
Mantine packages, components, and Styles API or style props involved
Lily component, native element, or adapter
State owner, callback translation, and DOM target
Styling transfer: variables, selectors, and removed classes
Retained Mantine packages and why
Before and after checks, intentional differences, and rollback
```

## Ground rules

- Decide explicitly whether `@mantine/hooks` and `@mantine/form` stay.
- Preserve externally consumed props, selectors, and form names, or migrate their callers together.
- Keep visible text, labels, and validation messages under application control.
- Use APIs verified in the installed Lily version. Label proposed additions.
- Report untested browsers, colour schemes, and assistive technologies explicitly.

## Self-check before answering

- Did every event-based or `(value, option)` callback become a correct value callback?
- Does every input that Mantine marked invalid still expose `aria-invalid` and a linked message?
- Are all `classNames`, `styles`, style props, and CSS module rules accounted for?
- Do modals close, trap focus, lock scrolling, and return focus as before?
- Which `@mantine` packages remain, and is each one agreed?

## Common pitfalls

- Spreading `form.getInputProps` onto Lily components and getting mismatched props.
- Treating `null` from a cleared Mantine Select as the same as an empty string.
- Removing the global stylesheet and losing base typography across unmigrated screens.
- Keeping `data-error` selectors that no Lily element sets.
- Leaving a provider mounted for an imperative API that no longer has callers.
- Deleting `@mantine/hooks` while other code still imports it.

## Example prompt

> Replace the Mantine sign-up form, its terms modal, and its
> notifications with Lily in our React app. Keep @mantine/hooks, keep
> our current blue theme, and show that the submitted fields, error
> messages, and focus return match the current version.

## Learn more

- [Mantine documentation](https://mantine.dev/) covers components, the Styles API, and theming.
- [Mantine form](https://mantine.dev/form/use-form/) and [Mantine hooks](https://mantine.dev/hooks/package/) describe the packages that may stay.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog and themes. Check them against the installed package.
- [[lily-design-system-react]] covers the target binding.
- [[ui-framework-from-base-ui-into-lily]], [[ui-framework-from-material-ui-into-lily]], [[ui-framework-from-chakra-ui-into-lily]], and [[ui-framework-from-ant-design-into-lily]] cover related sources.
- [[accessibility-testing]], [[screen-reader-testing]], and [[visual-testing]] cover complementary checks.
