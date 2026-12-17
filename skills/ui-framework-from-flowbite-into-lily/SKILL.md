---
name: ui-framework-from-flowbite-into-lily
description: Use when replacing Flowbite Tailwind components, flowbite JavaScript data attributes, flowbite-react, or flowbite-svelte with Lily Design System, or reviewing such a migration for behavior, accessibility, and styling. Flowbite mixes copied Tailwind markup with a script or component layer, so both need replacing; see [[ui-framework-from-daisyui-into-lily]] for a class-only Tailwind library, [[ui-framework-from-base-ui-into-lily]] for headless React primitives, and [[lily-design-system-react]], [[lily-design-system-svelte]], [[lily-design-system-vue]], or [[lily-design-system-html]] for the target binding.
---

# UI Framework from Flowbite into Lily

Replace Flowbite interactions with Lily Design System components while
keeping or deliberately changing their appearance. Flowbite reaches an
application in three forms, often mixed in one repository:

- **Copied markup** from the Flowbite documentation: long Tailwind class
  lists plus `data-*` attributes such as `data-modal-toggle`, which the
  `flowbite` script reads at start-up.
- **flowbite-react**: React components such as `Modal`, `Dropdown`, and
  `Tooltip`, customised through theme objects.
- **flowbite-svelte**: Svelte components with bindable state such as
  `bind:open`.

Each form hides behavior in a different place. Lily components render their
own semantics and keyboard behavior, a theme supplies appearance, and
Tailwind can remain for layout. For an implementation request, change the
code and run the checks. For a plan or review, use the same steps to find
decisions and missing evidence.

## Input required

- The pages or components in scope, the CSS entry file with Flowbite's
  theme import and plugin, any script that calls Flowbite init functions,
  and tests.
- The installed versions of `flowbite`, `flowbite-react`, or `flowbite-svelte`,
  and of Tailwind CSS.
- The target Lily binding, and whether Tailwind and the current look stay.
- Supported browsers, languages, server rendering, and the production
  content security policy.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions, in one batch.

1. Which journeys or components are in scope for this slice?
2. Which Lily binding should the result use?
3. Should the Flowbite look survive through Tailwind classes, or move to a Lily theme?
4. Which component props, data attributes, or classes do tests or other teams rely on?
5. Is dark mode driven by Tailwind's `dark:` variant, and must it carry over?

## Method

### 1. Find each Flowbite layer

Search packages, the script layer, data attributes, and the CSS setup.
Adapt these read-only searches to the source tree.

```sh
rg -n '"flowbite(-react|-svelte|-svelte-icons|-react-icons)?"|from .flowbite|flowbite/plugin|flowbite/src/themes'
rg -n 'initFlowbite|init(Modals|Dropdowns|Tooltips|Popovers|Accordions|Tabs|Drawers|Collapses)|new (Modal|Dropdown|Drawer|Tooltip)\('
rg -n 'data-(modal|dropdown|tooltip|popover|collapse|accordion|tabs|drawer|dismiss|carousel|dial)-[a-z]+'
rg -n 'theme=\{|createTheme|ThemeProvider|customTheme' --glob '*.{tsx,jsx,ts}'
```

The data attributes only work if the script has run after the markup
exists. In a single-page application, look for `initFlowbite()` or a
per-component init call inside lifecycle hooks or route changes. Record
where each one runs, because removing it can silently disable markup that
still looks correct.

### 2. Capture the journey before replacing it

For each interaction, record the accessible name, role, focus order,
Escape behavior, outside-click behavior, and where focus lands after
closing. Check a static backdrop (`data-modal-backdrop="static"`), a
dropdown opened twice, and a toast dismissed with `data-dismiss-target`.
Keep FormData fixtures for every form.

Copied Flowbite markup varies by snippet and by the version it was copied
from. Two modals in one codebase may carry different ARIA. Test each copy
rather than assuming they match.

### 3. Map Flowbite components to Lily

Open each Lily component's contract under `components/<slug>/` in the Lily
repository and the binding's source for props. Verified candidates:

- **Button, button group.** Button, IconButton with a required `label`, and
  ButtonGroup. `color`, `size`, `pill`, and `outline` props become theme or
  product CSS.
- **Modal.** Dialog, or AlertDialog for a confirmation, such as the
  `popup` delete modal. Lily opens the native `dialog` with `showModal()`.
- **Drawer.** Drawer, Sheet, or SlideOutDrawer for a modal side panel.
  A sidebar that is always visible is layout.
- **Dropdown.** DropdownMenu for actions, Popover for other content, and
  NavigationMenu or a `nav` of links for navigation.
- **Tooltip and Popover.** Tooltip and Popover. Placement comes from the
  theme's anchor positioning instead of Flowbite's Popper-based scripts.
- **Accordion and Collapse.** AccordionList with AccordionListItem, Details,
  or Collapsible. `data-accordion="collapse"` (one open) maps to `details`
  elements sharing a `name`.
- **Tabs.** TabBar, TabBarButton, and TabPanel.
- **Navbar, Sidebar, Footer, Breadcrumb, Pagination.** Header with
  NavigationMenu, Sidebar, Footer, BreadcrumbNav, and PaginationNav.
- **Alert, Toast, Badge, Banner.** Alert with `type`, Toast or Sonner, Badge
  or Tag, and Banner. A dismissible alert's close button gets a translated name.
- **Forms.** TextInput, TextAreaInput, Select, CheckboxInput, RadioGroup,
  SwitchButton for Toggle, RangeInput, FileInput or FileUpload, NumberInput,
  and SearchInput, composed in Field with Label, Hint, and ErrorMessage.
  Datepicker maps to DateInput or the Lily date-time picker helper.
- **Display.** Card, Avatar parts, Progress, ProgressSpinner, Skeleton,
  Table parts, Timeline as TimelineList, Stepper as StepList, Rating as
  FiveStarRatingRadioGroup or FiveStarRatingView, and Kbd.
- **Gaps.** Flowbite's speed dial and mega menu have no single Lily
  component. Compose them from Button and Popover, or from Header and
  NavigationMenu, and record the decision. Carousel exists, but Lily
  documentation discourages it; raise that as a product decision.

### 4. Translate state and events

- **Copied markup.** `data-modal-target`, `data-modal-toggle`, `data-modal-show`,
  and `data-modal-hide` pair a trigger with an ID. In Lily HTML, the page calls
  `showModal()` and `close()` on the dialog; in a framework binding, a prop
  such as `open` owns it. Replace `new Modal(el, options)` instances and their
  `onShow` or `onHide` callbacks with the new owner's handlers.
- **flowbite-react.** `show` and `onClose` become Lily Dialog's `open` and
  `onChange`. Flowbite's `dismissible` closes on an outside click, while Lily's
  `dismissible` controls Escape and the native cancel request. They are not
  the same option. Decide whether outside-click dismissal is still wanted,
  and if so, add and test a local handler.
- **flowbite-svelte.** `bind:open` usually maps to a bindable Lily prop such as
  Dialog's `open`. Check options such as auto-closing or outside-click closing
  in the installed version and record which ones the Lily version keeps.

List every place that closes an overlay and the order of effects, such as
saving, resetting a form, and moving focus.

### 5. Work through a flowbite-react modal

This flowbite-react source follows the library's documented structure.

```tsx
import { Button, Modal, ModalBody, ModalFooter, ModalHeader } from "flowbite-react"
import { useState } from "react"

export function TermsModal({ onAccept }: { onAccept: () => void }) {
  const [open, setOpen] = useState(false)
  return (
    <>
      <Button onClick={() => setOpen(true)}>Review terms</Button>
      <Modal show={open} onClose={() => setOpen(false)}>
        <ModalHeader>Terms of service</ModalHeader>
        <ModalBody><p className="text-gray-500">…</p></ModalBody>
        <ModalFooter>
          <Button onClick={() => { onAccept(); setOpen(false) }}>I accept</Button>
          <Button color="alternative" onClick={() => setOpen(false)}>Decline</Button>
        </ModalFooter>
      </Modal>
    </>
  )
}
```

In `@lilydesignsystem/react-headless`, Dialog renders a native `dialog` only
while `open` is true, opens it with `showModal()`, reports closing through
`onChange(false)`, and returns focus to the opener. Name it from the
visible heading with `aria-labelledby`.

```tsx
import { useState } from "react"
import { Button, Dialog } from "@lilydesignsystem/react-headless"

export function TermsModal({ onAccept }: { onAccept: () => void }) {
  const [open, setOpen] = useState(false)
  return (
    <>
      <Button onClick={() => setOpen(true)}>Review terms</Button>
      <Dialog open={open} onChange={setOpen} aria-labelledby="terms-title"
        className="terms-dialog">
        <h2 id="terms-title">Terms of service</h2>
        <p>…</p>
        <Button onClick={() => { onAccept(); setOpen(false) }}>I accept</Button>
        <Button onClick={() => setOpen(false)}>Decline</Button>
      </Dialog>
    </>
  )
}
```

The header's built-in close icon is gone; Decline and Escape cover it, and
any restored close button needs a translated name. Test that Escape closes,
Tab stays inside, focus returns to Review terms, and a backdrop click does
what the product decided. Use a generated ID if the component can render
twice on one page.

### 6. Move styling from Tailwind classes and theme objects

Flowbite's look lives in Tailwind classes, in its theme import and plugin,
and, for flowbite-react, in theme objects that override class strings per
component part.

- Decide per slice whether the Lily result uses a Lily theme, Tailwind
  classes on Lily elements, or both. Lily's repository documents running a
  theme beside Tailwind v4 at `docs/patterns/tailwind/index.md`: layer order
  first, the theme imported with `layer(lily)`, and Lily tokens mapped with
  `@theme inline`.
- Translate brand colours from Flowbite's theme or Tailwind configuration
  into Lily tokens such as `--color-primary` and `--color-primary-content`,
  keeping pairs together.
- Replace flowbite-react theme objects with CSS against Lily's base classes,
  such as `.dialog` and `.button`, or with a `className` on the component.
- Replace `dark:` variants with Lily themes on `data-theme` where the whole
  scheme changes, and keep Tailwind's `dark:` only for layout-specific tweaks.
- Replace Flowbite icon components with inline SVG or Lily Icon, hidden from
  assistive technology when the control already has a name.

Check that utilities do not remove focus indicators or shrink targets.

### 7. Verify and remove Flowbite

Run type checks, component tests, the production build, and a keyboard pass
after each slice. Check 200% zoom, 320 CSS pixel reflow, forced colours,
dark mode, and reduced motion. Verify screen reader output where names or
roles changed.

Search again for Flowbite packages, init calls, `data-*` hooks, theme imports,
and the plugin. Remove init calls only when no hooked markup remains, then
the CSS theme import, `@plugin "flowbite/plugin"`, and its `@source` line,
then the packages. Update the lockfile with the existing package manager.

## Output format

For an implementation, deliver the change and summarize the verification.
For a plan, order slices with overlays first, then forms, then navigation,
then display components. For a review, list behavior gaps first.

```text
Flowbite form (copied markup, flowbite-react, or flowbite-svelte) and its hooks
Lily component or composition, binding, and state owner
Option differences, such as outside-click versus Escape dismissal
Styling moved to theme tokens, Tailwind classes, or product CSS
Before and after checks: keyboard, focus return, FormData, and dark mode
Unresolved gaps and rollback
```

## Ground rules

- Read the installed Flowbite version; copied snippets and package APIs drift.
- Match options by behavior, never by prop name alone.
- Keep labels and messages in application text; Lily ships none.
- Verify each Lily component and prop in the installed binding.
- Keep Flowbite and Lily side by side until each slice is complete.

## Self-check before answering

- Does any markup still depend on a Flowbite init call that was removed?
- Did each `dismissible`, static backdrop, and outside-click rule get a deliberate decision?
- Does focus return to the trigger after every close path?
- Do forms submit the same fields and values as before?
- Do light and dark schemes still meet contrast on the converted parts?
- Which Flowbite packages, imports, and data attributes remain, and why?

## Common pitfalls

- Treating flowbite-react `dismissible` and Lily `dismissible` as the same option.
- Removing `initFlowbite()` while copied markup elsewhere still needs it.
- Keeping Flowbite's tooltip script and Lily Tooltip on the same trigger.
- Mapping a dropdown of navigation links to DropdownMenu.
- Leaving `aria-hidden` or `tabindex="-1"` from copied modal markup on the new dialog.
- Assuming one Flowbite snippet's markup matches another copy of the same component.

## Example prompt

> Our Next.js app uses flowbite-react modals and dropdowns plus copied
> Flowbite markup for tabs. Replace them with Lily React, keep Tailwind for
> layout, and keep the current colours. Show focus return, Escape, and
> outside-click behavior for each overlay.

## Learn more

- [Flowbite documentation](https://flowbite.com/docs/getting-started/introduction/) covers the Tailwind setup, data attributes, and JavaScript API being replaced.
- [Flowbite React](https://flowbite-react.com/) and [Flowbite Svelte](https://flowbite-svelte.com/) document the component packages.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog; its repository's `docs/patterns/tailwind/index.md` covers Lily beside Tailwind v4.
- [[lily-design-system-react]], [[lily-design-system-svelte]], [[lily-design-system-vue]], and [[lily-design-system-html]] cover the target bindings.
- [[ui-framework-from-daisyui-into-lily]], [[ui-framework-from-shadcn-ui-into-lily]], and [[ui-framework-from-base-ui-into-lily]] cover related source libraries.
- [[accessibility-testing]], [[screen-reader-testing]], and [[visual-testing]] cover complementary checks.
