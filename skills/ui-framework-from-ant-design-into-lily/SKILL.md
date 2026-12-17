---
name: ui-framework-from-ant-design-into-lily
description: Use when replacing Ant Design (antd) components, ConfigProvider theming, design tokens, Form validation, or imperative message, notification, and Modal APIs with Lily Design System in a React app, or reviewing such a conversion for behavior, accessibility, form data, and appearance. Distinct from [[ui-framework-from-material-ui-into-lily]], [[ui-framework-from-chakra-ui-into-lily]], and [[ui-framework-from-mantine-into-lily]] (other styled React kits) and [[ui-framework-from-base-ui-into-lily]] (unstyled primitives); this one covers moving Ant's built-in validation, data handling, and default locale text into application code. Use [[lily-design-system-react]] for the target binding.
---

# UI Framework from Ant Design into Lily

Replace Ant Design components with the smallest Lily Design System
composition that preserves what people can do. Ant Design does more
than render controls: `Form` validates, `Table` sorts, filters, and
pages, `Upload` sends files, and `ConfigProvider` supplies tokens,
locale text, and popup containers. Lily's headless bindings render
semantic markup with base classes, ship no CSS, and leave rules, data,
requests, and every visible word to the application. Plan for that work
explicitly; it is usually larger than the component swap.

For an implementation request, change the code and run the checks. For
a plan or review, use the same method to identify decisions and missing
evidence. Keep React, routing, data access, and state management stable
unless changing them is in scope.

## Input required

- The Ant components in scope, local wrappers, consumers, and tests.
- The resolved `antd` and `@ant-design/icons` versions from the
  lockfile. Major versions differ: for example, version 4 used
  `visible` and Moment.js where version 5 uses `open` and Day.js. Check
  the installed version's changelog for others.
- Every `ConfigProvider` in the tree, with its `theme` (`token`,
  `components`, and `algorithm`), `locale`, `componentSize`,
  `direction`, and `getPopupContainer` settings.
- Form rules, custom validators, and server-side validation contracts.
- The target Lily binding, usually `@lilydesignsystem/react-headless`,
  and its installed exports.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions, in one batch.

1. Which screens or journeys move first, and may Ant and Lily coexist meanwhile?
2. Should the Ant look stay through Lily's `ant-design` reference theme, or is a new theme part of the change?
3. Which locales and text directions must the result support, given that Ant supplied default button and pagination text?
4. Are complex Table, DatePicker, Upload, or Tree features in scope, or do they stay for now?
5. Which `.ant-*` class names, test IDs, or form field names do tests or other systems rely on?

## Method

### 1. Find the real dependency boundary

Start with manifests, lockfiles, imports, and re-exports. Adapt these
read-only searches to the source tree.

```sh
rg -n "from 'antd|from \"antd|@ant-design/(icons|cssinjs|pro-components|charts)|dayjs|moment"
rg -n 'ConfigProvider|theme\.useToken|darkAlgorithm|compactAlgorithm|App\.useApp|StyleProvider'
rg -n 'Form\.useForm|Form\.Item|Form\.List|rules=|onFinish|validateFields|valuePropName'
rg -n 'message\.(success|error|info|warning|loading|open)|notification\.|Modal\.(confirm|info|error|warning)'
rg -n 'getPopupContainer|destroyOnClose|forceRender|prefixCls|\.ant-[a-z-]+'
```

Record what lives above the tree: nested `ConfigProvider` instances, the
`App` component that gives `App.useApp()` its context, any
`StyleProvider` for server rendering or cascade layers, and locale
imports such as `antd/locale/en_US`. Each supplies behavior, text, or
style that the replacement must provide another way.

### 2. Capture an interaction before replacing it

Pick one complete journey and record the accessible name, role, state,
focus order, submitted data, and result. Ant adds behavior that is easy
to lose:

- `Form.Item` wires `name`, `rules`, `dependencies`, and
  `validateTrigger`, shows messages, and can scroll to the first error
  (`scrollToFirstError`). `onFinish` receives a values object, not a
  native submission.
- `Modal` shows default OK and Cancel text from the locale, and `onOk`
  with `confirmLoading` keeps it open while a request runs.
- `Popconfirm` attaches a small confirmation to its child trigger and
  closes on outside clicks.
- `Table` keeps sorting, filtering, selection, and pagination state and
  reports changes through `onChange(pagination, filters, sorter)`.
- `message`, `notification`, and `Modal.confirm` are imperative and
  may read theme and locale from `App` context only when called through
  `App.useApp()`.

Write a regression test at the user boundary. Query by role and name,
never by `.ant-btn` or hashed CSS-in-JS class names.

### 3. Map each component to a Lily responsibility

Verify every name against the binding's exports before using it. The
Lily repository's `docs/migrating/ant-design.md` keeps a fuller table,
and its `compare/compare.tsv` has an Ant column.

- **Button, Dropdown.Button, and FloatButton.** Button, IconButton,
  SplitButton, and FloatButton (check its contract). `type="primary"`,
  `danger`, and `size` become CSS. `loading` becomes busy text plus
  `aria-busy`. `htmlType="submit"` becomes `type="submit"`.
- **Form and Form.Item.** Form with Field, Label, Hint, ErrorMessage,
  and ErrorSummary. Rules move into your validation code.
- **Inputs.** Input to TextInput, Input.Password to PasswordInput,
  Input.Search to SearchInput, Input.TextArea to TextAreaInput or
  TextAreaInputWithCharacterCounter (for `showCount`), InputNumber to
  NumberInput, Input.OTP to PinInputDiv, and Mentions to MentionsInput.
- **Choice controls.** Checkbox to CheckboxInput or CheckboxGroup,
  Radio.Group to RadioGroup with RadioInput, Switch to SwitchButton,
  Segmented to SegmentGroup, Rate to FiveStarRatingRadioGroup, and Slider
  to Slider or RangeFieldset.
- **Select family.** Select to Select, Listbox, or MultiSelect
  (`mode="multiple"`); `mode="tags"` to TagInputDiv; AutoComplete to
  Combobox; Cascader to Cascader; TreeSelect to TreeSelect (check its
  contract); Transfer to TransferList.
- **Dates and files.** DatePicker to DateInput or the date-time-picker
  helper, RangePicker to DateRange, TimePicker to TimeInput, and Upload
  to FileInput or FileUpload. Sending files stays in your code.
- **Overlays.** Modal to Dialog, `Modal.confirm` to AlertDialog, Drawer
  to Drawer or Sheet, Popover to Popover, Tooltip to Tooltip, Dropdown
  to DropdownMenu or ContextMenu, and Popconfirm to PopconfirmDialog or
  AlertDialog.
- **Feedback.** `message` and `notification` to Toast or Notification
  rendered from state, Alert to Alert, Spin to Loading, Progress to
  Progress or Meter, Skeleton to Skeleton, Result to InfoState, and
  Empty to EmptyState.
- **Navigation.** Menu used for site navigation to NavigationMenu or
  TreeNav, Breadcrumb to BreadcrumbNav, Pagination to PaginationNav,
  Steps to StepList, Tabs to TabBar, TabBarButton, and TabPanel, Anchor
  to ContentsNav, and Tour to Tour.
- **Data display and layout.** Table to the Table family or DataTable
  plus the data-grid helper, Descriptions to DescriptionList or
  SummaryList, Tag to Tag, Badge to Badge, Avatar to Avatar or
  AvatarGroup, Card to Card, Collapse to AccordionList, Timeline to
  TimelineList, Tree to TreeList or TreeNav, Statistic to Statistic,
  Layout to GrailLayout, Row and Col to Grid, Flex and Space to
  FlexStack, Divider to Separator, Splitter to Resizable, Watermark to
  Watermark, and QRCode to QrCodeImage.

Gaps include `ConfigProvider` itself, `theme.useToken`,
`Grid.useBreakpoint`, and motion props. Use CSS custom properties, media
queries, and CSS transitions.

### 4. Translate state, validation, and imperative APIs

Lily's React headless components usually call `onChange(value)` with
the value only. Ant inputs pass change events, Select passes
`(value, option)`, and Checkbox passes an event whose
`target.checked` holds the state. Rewrite each handler.

Move `rules` into a validation function that returns messages keyed by
field. Run it on submit, and on blur or change only where the source did.
Keep server-side messages in the same map. Set `aria-invalid` and
`aria-describedby` on each invalid input, render an ErrorSummary with
links to the fields, and move focus to the summary. Preserve nested
names from `Form.List` or array paths in `name` by choosing explicit
`name` attributes, then compare FormData.

Replace each imperative call with state. `message.success("Saved")`
becomes a state entry that renders a Toast. `Modal.confirm({...})`
becomes an AlertDialog whose `open` state and handlers live in the
caller. Remove `getPopupContainer`: Lily dialogs use the native top
layer and popovers use the Popover API.

Lily's PopconfirmDialog is a non-modal `role="alertdialog"` panel with
`popover="manual"`. It renders your title, description, and both button
labels, but the caller owns opening, positioning near the trigger,
moving focus into it, closing on Escape, and returning focus. Use
AlertDialog when you need the browser's modal focus handling.

### 5. Work through a validated form

This Ant source validates a required field and submits values.

```tsx
import { Button, Form, Input, Select } from "antd"

type Values = { name: string; role: string }

export function InviteForm({ onInvite }: { onInvite: (v: Values) => void }) {
  return (
    <Form layout="vertical" onFinish={onInvite} initialValues={{ role: "viewer" }}>
      <Form.Item name="name" label="Name" rules={[{ required: true, message: "Enter a name" }]}>
        <Input />
      </Form.Item>
      <Form.Item name="role" label="Role">
        <Select options={[{ value: "viewer", label: "Viewer" }, { value: "editor", label: "Editor" }]} />
      </Form.Item>
      <Button type="primary" htmlType="submit">Invite</Button>
    </Form>
  )
}
```

Here is a Lily React version. Lily Form prevents the default submission
before calling `onSubmit`. ErrorSummary renders `role="alert"` and
`tabIndex={-1}` but does not focus itself, so an effect does.

```tsx
import { useEffect, useState } from "react"
import { Button, ErrorSummary, Field, Form, Select, TextInput } from "@lilydesignsystem/react-headless"

export function InviteForm({ onInvite }: { onInvite: (v: Values) => void }) {
  const [name, setName] = useState("")
  const [role, setRole] = useState("viewer")
  const [nameError, setNameError] = useState<string>()
  const [attempt, setAttempt] = useState(0)
  useEffect(() => {
    if (nameError) document.getElementById("invite-errors")?.focus()
  }, [nameError, attempt])
  return (
    <Form label="Invite" noValidate onSubmit={() => {
      const error = name.trim() ? undefined : "Enter a name"
      setNameError(error)
      setAttempt((n) => n + 1)
      if (!error) onInvite({ name, role })
    }}>
      {nameError && (
        <ErrorSummary id="invite-errors" title="There is a problem">
          <ul><li><a href="#invite-name">{nameError}</a></li></ul>
        </ErrorSummary>
      )}
      <Field label="Name" required inputId="invite-name" error={nameError}>
        <TextInput id="invite-name" name="name" value={name} onChange={setName}
          aria-invalid={nameError ? true : undefined}
          aria-describedby={nameError ? "invite-name-error" : undefined} />
      </Field>
      <Field label="Role" inputId="invite-role">
        <Select id="invite-role" name="role" label="Role" value={role} onChange={setRole}>
          <option value="viewer">Viewer</option>
          <option value="editor">Editor</option>
        </Select>
      </Field>
      <Button type="submit">Invite</Button>
    </Form>
  )
}
```

Field derives the error ID from `inputId` as `invite-name-error`.
Lily Select requires a `label`, which becomes `aria-label`; keep it
identical to the visible label. "There is a problem" was not on screen
before, so agree on that text and translate it. Ant validated on change
after the first attempt; decide whether to keep that timing. Test an
empty submission, the summary link moving focus to the field, a
correction, and a second failed submission.

### 6. Transfer styling from tokens and CSS-in-JS

Ant Design 5 generates styles at run time from design tokens. Read the
resolved values with `theme.useToken()` in a scratch component, or from
the computed styles of a running page, then map them into the tokens
your Lily theme uses.

Lily ships an `ant-design.css` reference theme in its `themes` folder.
Its header says it tracks Ant Design 5 default tokens and is an
independent implementation. Load it as a starting point, then override
its custom properties with your `ConfigProvider` values.

- `colorPrimary`, `colorError`, `colorSuccess`, `colorWarning`, and
  `colorInfo` map to `--color-primary`, `--color-error`,
  `--color-success`, `--color-warning`, and `--color-info`.
- `colorBgContainer` and `colorBgLayout` map to base surface tokens such
  as `--color-base-100` and `--color-base-200`.
- `borderRadius`, `fontSize`, and `controlHeight` map to component
  tokens such as `--lily-button-border-radius`,
  `--lily-button-font-size`, and `--lily-button-min-height`.
- `components.Button` and other component tokens become rules on Lily's
  base classes, such as `.button`.
- `darkAlgorithm` becomes a dark theme selected with `data-theme` or
  `prefers-color-scheme`; `compactAlgorithm` becomes smaller spacing
  tokens.

Check the token names in the theme file you load. Replace
`.ant-btn-primary`, `.ant-form-item-has-error`, and similar selectors
with your own modifier classes and state from the real DOM, such as
`:disabled`, `[aria-invalid="true"]`, and `[aria-expanded="true"]`.
`@ant-design/icons` can stay; mark decorative icons `aria-hidden` and
give icon-only buttons a `label`.

Ant's `locale` supplied text such as OK, Cancel, and pagination labels.
Lily has no default text, so add every one of those strings to your own
translation files, and format dates and numbers with `Intl` in the
user's locale. Check right-to-left layout if `direction="rtl"` was used.

### 7. Test overlays and feedback as a stack

Open a dropdown inside a modal. Escape should close the dropdown first
and the modal second. Tab must stay in the top modal, and closing it
must return focus to the opener. Confirm that each former `message` or
`notification` is announced once, stays long enough to read, and never
holds the only copy of an error.

### 8. Verify and retire the old dependency

Run type checks, component tests, and browser tests after each slice.
Exercise keyboard, pointer, touch, 200% zoom, forced colors, each
supported locale, and the supported browser engines. Compare
screenshots, FormData or submitted values, and focus traces between
builds.

Remove `ConfigProvider`, `App`, and `StyleProvider` only when nothing
below them imports `antd`. Remove server-side style extraction and any
CSP allowances added for run-time style tags. Search again for `antd`,
`@ant-design/`, and date libraries that only Ant needed. Update the
manifest and lockfile with the existing package manager and confirm a
clean build.

## Output format

For an implementation, deliver the change and summarize verification.
For a plan, order slices by dependency and risk. For a review, report
the highest-impact behavior gaps first. Use one entry per interaction.

```text
Interaction / entry point
Ant components, ConfigProvider settings, and rules involved
Lily component, native element, or adapter
State owner, validation and event translation, and DOM target
Text moved from Ant locale into application translations
Styling transfer: tokens, selectors, and removed classes
Before and after checks, intentional differences, and rollback
```

## Ground rules

- Move validation, sorting, filtering, and requests into application code with tests.
- Replace every Ant default string with application-supplied, translated text.
- Preserve externally consumed props, selectors, and form names, or migrate their callers together.
- Use APIs verified in the installed Lily version. Label proposed additions.
- Report untested locales, browsers, and assistive technologies explicitly.

## Self-check before answering

- Does each former rule still run at the same moment and show the same message?
- Does an invalid submission move focus to a summary that links to each field?
- Is every imperative `message`, `notification`, and `Modal` call now state-driven?
- Are OK, Cancel, and pagination labels supplied in every supported locale?
- Which `antd` and `@ant-design` packages remain, and who still imports them?

## Common pitfalls

- Swapping components and forgetting that `Form.Item` did the validation.
- Losing default button text because Ant's locale supplied it.
- Using PopconfirmDialog without adding the focus and Escape handling it leaves to the caller.
- Keeping `getPopupContainer` logic for overlays that now use the top layer.
- Styling against hashed CSS-in-JS class names that no longer exist.
- Treating the `ant-design` reference theme as an exact copy of the installed Ant version.

## Example prompt

> Replace the Ant Design invite form, its delete confirmation, and its
> success messages with Lily in our React app. Start from the Lily
> ant-design theme with our ConfigProvider colours, keep English and
> Arabic text, and show that validation errors, focus, and submitted
> values match the current version.

## Learn more

- [Ant Design components](https://ant.design/components/overview/) describe the source contracts.
- [Ant Design theme customization](https://ant.design/docs/react/customize-theme) explains tokens, algorithms, and ConfigProvider.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog and themes. Check them against the installed package.
- [[lily-design-system-react]] covers the target binding.
- [[ui-framework-from-base-ui-into-lily]], [[ui-framework-from-material-ui-into-lily]], [[ui-framework-from-chakra-ui-into-lily]], and [[ui-framework-from-mantine-into-lily]] cover related sources.
- [[accessibility-testing]], [[screen-reader-testing]], and [[visual-testing]] cover complementary checks.
