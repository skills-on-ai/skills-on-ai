---
name: ui-framework-from-base-ui-into-lily-ui
description: Use when replacing Base UI primitives, compound components, or local wrappers with Lily Design System, or reviewing a partial conversion for behavior, accessibility, and styling. Keep the current web framework unless a change is requested. Use [[lily-design-system-react]] or [[lily-design-system-svelte]] for one binding, and [[web-framework-from-react-into-svelte]] for a framework conversion.
---

# UI Framework from Base UI into Lily UI

Replace a Base UI interaction with the smallest Lily Design System
composition that preserves what people can do. Work from the rendered
control back to its callers. A single button might open a menu, anchor
a tooltip, carry a ref, and restore focus when a dialog closes.

For an implementation request, change the code and run the checks. For
a plan or review, use the same method to identify decisions and missing
evidence. Keep routing, data access, styling tools, and the host framework
stable unless changing them is in scope.

## Input required

- The source component, local wrappers, consumers, styles, and tests.
- The resolved Base UI version, target Lily binding, installed exports,
  and any theme or visual requirements.
- The supported browsers, input methods, languages, rendering modes, and
  production content security policy.
- The boundary of the change and the behavior that must survive it.

## Questions to ask first

Inspect the repository and supplied examples first. Ask only unresolved
questions that change the work, in one batch.

1. Which components or journeys are in scope?
2. Which framework and Lily binding should the result use?
3. Should the current appearance stay, or is a named theme part of the change?
4. Which public props, selectors, events, or form payloads have external consumers?
5. Which differences are intentional, and how will we verify them?

## Method

### 1. Find the real dependency boundary

Start with manifests, lockfiles, imports, and re-exports. Follow each
wrapper to at least one ordinary use and its most demanding use. Search
copied primitives, examples, stories, tests, and style rules too. Adapt
these read-only searches to the source tree.

```sh
rg -n '@base-ui/|@base-ui-components/|mergeProps|useRender|focusableWhenDisabled'
rg -n 'onOpenChange|onCheckedChange|asChild|render=|Portal|Positioner'
rg -n 'data-(state|open|closed|disabled|highlighted)|aria-(expanded|pressed|checked)'
```

Treat matches as leads. Check the import behind each symbol. A locally
named Button may wrap Base UI, a native control, or another library.
Record any provider, portal container, event composition, animation,
or form registration supplied outside the visible component.

### 2. Capture an interaction before replacing it

Pick one complete journey. Run it against the source and record the
accessible name, role, state, focus sequence, submitted data, and result.
Capture loading, rejection, cancellation, and a second opening. Include
screenshots of focus and error states along with the resting state.

For a menu that opens an editor, press Enter on the trigger, move to
Edit, activate it, change a field, and cancel. Record where focus lands
as the menu disappears. Repeat after the edited item has been removed.
This reveals whether the menu item, persistent trigger, or next row owns
focus restoration.

Write a regression test at the user boundary. Query by role and name.
Keep selectors for internal parts only where the part itself is a
documented integration point. Preserve a known source defect as an
explicit finding and agree on the intended result before copying it.

### 3. Choose a replacement for each responsibility

Inspect the target package's public exports, type declarations, rendered
HTML, and tests. Check package compatibility in the lockfile. Examples
for another Lily binding or an unreleased branch are leads to verify.
A permissive rest-prop type can accept a prop that does nothing.

Classify each use as a direct Lily control, a composition, a native
element, a small local adapter, or an unresolved gap. For an adapter,
name the missing behavior and the test that would allow its removal.
Keep the original implementation working for a gap when the migration
can be staged.

Use these as candidates and verify them against the chosen binding.

- **Button and Toggle.** Check Lily Button, a native button, or an
  anchor for navigation. Preserve the form button type, pressed state,
  accessible name, and whether a busy action stays in the tab order.
- **Field, Input, and Checkbox.** Try Field with the appropriate input
  or a native control. Check where the ID and label land. For a checkbox,
  compare the hidden input, checked value, unchecked omission, mixed
  state, reset behavior, and validation. FormData is the decisive check.
- **Select, Combobox, and RadioGroup.** Prefer a native select for a
  simple list. For editable choices, distinguish typed text, highlighted
  option, and committed value. Preserve grouping, clearing, keyboard
  navigation, and the submitted ID. Test two options with identical text.
- **Dialog, AlertDialog, and drawers.** Inspect Dialog, AlertDialog,
  Drawer, or a native dialog. Match modality, naming, initial focus,
  dismissal, scrolling, and return focus. A visual warning alone does
  not establish the need for an alert dialog.
- **Menu, Popover, and Tooltip.** Inspect DropdownMenu, Popover, and
  Tooltip individually. An action menu, a panel of form controls, and
  a description for a trigger have different keyboard behavior. Check
  who supplies the trigger, anchors the panel, and handles dismissal.
- **Collapsible, Accordion, and tabs.** Inspect the generated disclosure
  and panel elements. Verify independent versus exclusive expansion,
  controlled updates, disabled items, arrow keys, and whether collapsed
  content remains mounted. A reset form inside a panel is observable.
- **Compound controls.** Check whether Lily supplies the behavior,
  the markup, or only a container. For a resize handle, distinguish live
  changes from a committed size. For a record form, keep draft creation,
  validation, and persistence separate from visual field grouping.

### 4. Rebuild composition on the correct element

Trace Base UI's `render` prop, `useRender`, merged props, refs, and
context down to the interactive DOM node. Draw the target element tree
before replacing a multi-part trigger. If Lily renders its own button,
pass supported trigger content. Nesting another button creates a second
activation target.

List the events that must run and their order. Confirm which callbacks
receive a value, a browser event, or change details with a reason or
cancellation mechanism. Preserve veto behavior explicitly. A notification
after a close cannot prevent an earlier state change. Test an owner that
rejects the requested value and an owner that changes it externally.

Give one owner responsibility for each open state, focus trap, outside
press, and Escape handler. Move a whole trigger and popup together when
their parts depend on shared context. Preserve meaningful IDs, descriptions,
test hooks, and access to the real focus target. Stop spreading obsolete
library props onto DOM elements.

### 5. Work through a focusable busy action

Suppose a nonsubmit action must remain focused while its request runs.
The caller owns the busy state and guards the underlying operation. This
React source uses Base UI's focusable disabled option.

```tsx
import { Button } from "@base-ui/react/button"

type Props = { busy: boolean; label: string; onRun: () => void }

export function RunButton({ busy, label, onRun }: Props) {
  return (
    <Button type="button" disabled={busy} focusableWhenDisabled
      aria-busy={busy} onClick={onRun}>
      {label}
    </Button>
  )
}
```

Here is a Lily React version for a binding that forwards button attributes
and lacks a dedicated focusable-disabled option. Keep the native button
focusable. Communicate unavailability and suppress activation together.

```tsx
import type { MouseEvent } from "react"
import { Button } from "@lilydesignsystem/react-headless"

type Props = { busy: boolean; label: string; onRun: () => void }

export function RunButton({ busy, label, onRun }: Props) {
  return (
    <Button type="button" aria-disabled={busy} aria-busy={busy}
      onMouseDown={(event: MouseEvent<HTMLButtonElement>) => {
        if (busy) event.preventDefault()
      }}
      onClick={(event) => {
        if (busy) {
          event.preventDefault()
          event.stopPropagation()
          return
        }
        onRun()
      }}>
      {label}
    </Button>
  )
}
```

The mouse-down guard preserves existing focus during a busy press. In
WebKit, a click guard alone can run after focus has already moved. The
click guard still matters for keyboard activation. Keep both guards
local to this control and test touch input separately.

Run the same test on both implementations. Delay completion, activate
once, press Enter and Space again, and click with a pointer. Expect one
operation, an accessible busy state, and retained focus. Release the
request and verify another activation succeeds. Use a real pointer for
the repeated click because a test helper may refuse to click a control
with `aria-disabled`.

If the source submits a form, preserve `type="submit"` and guard the
form's submission path too. Test Enter from a text input and any
programmatic submission path. A click guard alone cannot cover them.
Prefer a supported focusable-disabled option when the selected binding
provides one with the required behavior.

### 6. Test overlays as a stack

Open a menu near each viewport edge. Check keyboard opening, the first
focused item, scrolling, resizing, zoom, and long labels. Exercise the
fallback if CSS anchor positioning is unavailable. Verify that a tooltip
appears for keyboard users, stays visible while hovered, and closes on
Escape without moving focus.

Open a second dialog above a form. Tab and Shift+Tab must stay in the
top modal. Escape should dismiss only the top eligible layer. Try a
popup inside the dialog first. Close the lower layer first in a separate
test and verify that the background stays inert until the last modal
closes. Check that the page then scrolls normally. Use one coordinator
for stacked locks and restore only state it owns.

For a slow or failed import, keep a named, dismissible surface available.
Offer localized retry and close actions. A late completion must respect
a closed dialog, a newer opening, or a different topmost modal.

### 7. Transfer styling without changing semantics

Inventory the computed styles of real states, including hover plus
keyboard focus, selected plus focus, and invalid plus disabled. Trace
which selectors depend on old wrappers, attributes, CSS variables,
portal ancestry, or transition states. Verify the attributes on the new
DOM. A rule for `aria-pressed` will miss a radio exposing `aria-checked`.
Keep the correct semantics and change the selector.

Adopt headless behavior and visual changes in separable steps. Use the
chosen token palette and narrowly scoped variants. Test one control
without the new theme, with each supported theme, and surrounded by
unmigrated controls. Check body-level portals, first paint, forced
colors, reduced motion, long translated labels, and 200% zoom.

Measure the compiled bytes actually requested. Utility classes can
move styling into source markup. File counts and handwritten CSS lines
cannot establish download size. Remove old class merging, utility
plugins, or animation dependencies only after checking every consumer.

### 8. Verify and retire the old dependency

Run type checks, component tests, and production browser tests after
each slice. Exercise keyboard, mouse, touch, narrow screens, and the
supported browser engines. Verify screen reader output where labels,
focus, or announcements changed. Distinguish observed speech from
accessibility tree inspection.

Compare source and target screenshots, form payloads, focus traces,
network calls, and failure recovery. Recheck server-rendered markup
and hydration if applicable. Inspect the built page under the real
content security policy, especially after removing a provider. Test the
absence of policy violations and a deliberately blocked test fixture.

Search again for old imports, wrappers, providers, selectors, and
dependency entries. Inspect the production graph for both libraries.
When the last consumer is gone, update the manifest and lockfile with
the existing package manager. Check the clean build and the rollback
path. Keep unrelated changes out of the conversion.

## Output format

For an implementation, deliver the change and summarize the verification.
For a plan, order the slices by dependency and risk. For a review, report
the highest-impact behavior gaps first. Use one entry per interaction.

```text
Interaction / entry point
Source behavior and evidence
Lily binding and component, native element, or adapter
State owner, DOM target, and event translation
Before and after checks, including failure and keyboard paths
Intentional differences, unresolved gaps, and rollback
```

## Ground rules

- Preserve externally consumed interfaces or migrate their callers together.
- Keep labels, business rules, authorization, and writes under application control.
- Use published APIs verified in the target version. Label proposed additions.
- Preserve keyboard access during loading, errors, and recovery.
- Restrict changes to the requested scope. Report untested cases explicitly.

## Self-check before answering

- Does each trigger produce one intended interactive element and one action?
- Can the caller reject, reset, or externally change the value as before?
- Do both builds submit the same fields, names, and values?
- Does dismissal restore focus and scrolling even when layers close out of order?
- Do visual states match the real DOM in every supported theme?
- Which Base UI dependencies remain, and which users still need them?

## Common pitfalls

- Renaming imports while losing behavior supplied by a parent or portal.
- Treating a boolean change callback as a DOM event or discarding its reason.
- Assuming an attribute accepted by TypeScript implements an interaction.
- Keeping two focus managers or dismissing two layers with one Escape.
- Styling disabled controls without preventing activation.
- Treating a matching screenshot as proof of keyboard or form parity.

## Example prompt

> Replace the Base UI menu and settings dialog with Lily in the existing
> framework. Keep the current appearance and form payload. Show that
> keyboard users can cancel, a failed save keeps the draft, and a busy
> action cannot submit twice. Identify any behavior that still needs a
> local adapter.

## Learn more

- [Base UI composition](https://base-ui.com/react/handbook/composition) explains custom elements, refs, and merged props.
- [Base UI Button](https://base-ui.com/react/components/button) and [Dialog](https://base-ui.com/react/components/dialog) describe the source contracts.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog and examples. Check them against the selected package.
- [[lily-design-system-react]] and [[lily-design-system-svelte]] cover the respective bindings.
- [[accessibility-testing]], [[screen-reader-testing]], and [[visual-testing]] cover complementary checks.
- [[web-framework-from-react-into-svelte]] covers a separate change of web framework.
