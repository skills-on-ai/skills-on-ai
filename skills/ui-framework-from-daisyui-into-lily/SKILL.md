---
name: ui-framework-from-daisyui-into-lily
description: Use when replacing daisyUI component classes, its Tailwind plugin, CSS-only interaction tricks, or data-theme themes with Lily Design System in any web framework, or reviewing such a migration. daisyUI supplies class names but little behavior, so the work is mostly adding real semantics; see [[ui-framework-from-flowbite-into-lily]] for Tailwind components with JavaScript, [[ui-framework-from-bootstrap-into-lily]] for a non-Tailwind class library, and [[lily-design-system-svelte]], [[lily-design-system-react]], [[lily-design-system-vue]], or [[lily-design-system-html]] for the target binding.
---

# UI Framework from daisyUI into Lily

Replace daisyUI class names with Lily Design System components that render
the semantics, keyboard behavior, and ARIA themselves. daisyUI is a Tailwind
CSS plugin: `btn`, `card`, `modal`, and `tabs` are styles applied to markup
you write, and several of its interactive patterns run on CSS alone, through
hidden checkboxes, radio inputs, focus, or `details`. A conversion is
therefore less a component swap than a chance to add behavior that was never
there, without losing the look.

Lily's repository has a generated map at `docs/migrating/daisyui.md`, prepared
against daisyUI 5, and a pattern for running a Lily theme beside Tailwind v4 at
`docs/patterns/tailwind/index.md`. Use them as candidate lists, then prove
each replacement with the method below. For an implementation request,
change the code and run the checks. For a plan or review, use the same
steps to find decisions and missing evidence.

## Input required

- The templates or components in scope, the CSS entry file with the
  `@plugin "daisyui"` block, any custom `@plugin "daisyui/theme"` blocks, and tests.
- The daisyUI and Tailwind versions, and any wrapper package between the
  application and daisyUI classes.
- The web framework, the Lily binding to use, and whether Tailwind stays.
- The themes users can choose, how the choice is stored, and supported browsers.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions, in one batch.

1. Which screens or components are in scope for this slice?
2. Which Lily binding should the result use, or is the target plain HTML?
3. Will Tailwind stay for layout, or should the result drop it entirely?
4. Must each daisyUI theme the product offers keep its exact colours?
5. Which class names do tests, analytics, or content editors depend on?

## Method

### 1. Find every daisyUI class and CSS-only behavior

daisyUI has no imports in component code, so search class names and the
stylesheet. Adapt these read-only searches to the source tree.

```sh
rg -n '@plugin\s+"daisyui|daisyui/theme|require\(.daisyui|daisyui' --glob '!node_modules'
rg -n '\b(btn|card|modal|drawer|dropdown|tabs?|collapse|menu|navbar|alert|toast|badge|tooltip|join|swap|steps|dock)\b' --glob '*.{html,svelte,vue,jsx,tsx,astro}'
rg -n 'modal-toggle|drawer-toggle|tab-content|collapse-(arrow|plus)|theme-controller|data-tip=|data-theme='
rg -n 'type="(checkbox|radio)"[^>]*class="[^"]*(modal|drawer|tab|collapse|swap|theme-controller)'
```

Short names such as `menu`, `tab`, and `list` collide with ordinary words,
so confirm each hit is a class. If the plugin sets a `prefix`, search the
prefixed names instead. For each match, record which mechanism drives it:

- **Checkbox.** `drawer-toggle`, the legacy `modal-toggle`, `swap`, and
  `collapse` with a checkbox keep state in a hidden input.
- **Radio.** Radio tabs and radio-driven accordions submit nothing useful
  but do sit in the tab order as radios.
- **Focus or `details`.** Dropdowns stay open while something inside has focus
  or while a `details` element is open.
- **Pseudo-element text.** `tooltip` shows `data-tip` through CSS `content`,
  which assistive technology may not read.
- **Native dialog.** The recommended modal is a `dialog` opened with
  `showModal()`, which is already close to Lily.

### 2. Capture the journey, including what is missing

Record the accessible name, role, focus order, Escape behavior, and form
payload for each interaction. daisyUI journeys often expose defects: a drawer
that does not trap focus, tabs announced as radio buttons, or a tooltip that
is the only name of an icon button. List these as findings and agree which
ones the migration fixes, because fixing them changes behavior that tests
may encode.

Write a regression test that queries by role and name. Assert the improved
behavior for fixed defects, and keep FormData fixtures for every form.

### 3. Map each pattern to Lily

Start from Lily's `docs/migrating/daisyui.md` and open each component's
contract under `components/<slug>/`. Verified candidates:

- **`btn`, `join`.** Button, IconButton with a required `label`, and
  ButtonGroup. Colour, size, and outline modifiers become theme or product CSS.
- **`modal`.** Dialog, or AlertDialog for a confirmation. Lily opens the
  native `dialog` with `showModal()` and returns focus to the opener, so the
  `modal-backdrop` form and `method="dialog"` tricks are no longer needed.
- **`drawer`.** Drawer, Sheet, or SlideOutDrawer: a modal `dialog` at an
  edge, so the page behind is inert and Escape closes it. A sidebar that is
  always visible on wide screens is layout, not a drawer.
- **`dropdown`.** DropdownMenu for actions, Popover for other content.
- **`menu`, `navbar`, `dock`.** NavigationMenu inside Header, or a `nav` of
  real links. Menu with MenuItem is only for actions.
- **`tabs` and `tab`.** TabBar, TabBarButton, and TabPanel, which add arrow
  keys and panel labelling. Tabs that link to separate pages are navigation.
- **`collapse` and accordions.** Details, or AccordionList with
  AccordionListItem. Native `details` sharing one `name` attribute gives
  exclusive expansion instead of radios.
- **`alert`, `toast`, `badge`, `status`.** Alert with `type`, Toast or
  Notification, Badge or Tag, and StatusLight, whose word is required.
- **`tooltip`.** Tooltip, a real `role="tooltip"` element shown on hover and
  keyboard focus. The control keeps its own accessible name.
- **Form classes.** TextInput, TextAreaInput, Select, CheckboxInput,
  RadioGroup, SwitchButton for `toggle`, RangeInput, FileInput, and Fieldset,
  composed in Field with Label, Hint, and ErrorMessage. daisyUI's `validator`
  hint becomes a linked ErrorMessage and, on submit, ErrorSummary.
- **Display.** Card, Hero, Avatar parts, Progress, Meter for `radial-progress`,
  Loading, Skeleton, StepList, TimelineList, Table parts, Kbd, and Separator.
- **`swap` and `theme-controller`.** ToggleButton for a two-state control and
  ThemeSelect, or the theme picker helper, for choosing a theme.

daisyUI's `mask`, `artboard`, and colour utilities have no Lily component.
Lily's guide also discourages carousels; raise that as a product decision.

### 4. Replace CSS state with component state

Each hidden checkbox or radio that held UI state needs a new owner. In a
framework binding, the Lily component's bindable prop owns it, such as
Dialog's `open` or Tooltip's `visible`. Remove the hidden input and the
`label for` that toggled it, then check that no script or test still reads
`checked` on it. A drawer opened by `label for="my-drawer"` becomes a button
that sets `open`, which also gives it a proper button role.

Where state was in the URL or persisted, such as a theme choice the application
saves from a `theme-controller` input, keep that persistence explicitly.

### 5. Work through a tooltip on an icon button

This Svelte source relies on `data-tip` for the only visible description
of an icon-only button. The button has no accessible name.

```svelte
<div class="tooltip tooltip-bottom" data-tip="Copy link">
  <button class="btn btn-square btn-ghost" onclick={copyLink}>
    <svg aria-hidden="true"><!-- icon --></svg>
  </button>
</div>
```

In `@lilydesignsystem/svelte-headless`, IconButton requires `label` and
renders a native button, and Tooltip with `triggerId` shows on hover and
keyboard focus and hides on Escape. Because the tooltip repeats the name,
hide it from assistive technology so the name is not read twice.

```svelte
<script lang="ts">
  import { IconButton, Tooltip } from "@lilydesignsystem/svelte-headless";
  let { copyLink }: { copyLink: () => void } = $props();
</script>

<IconButton id="copy-link" label="Copy link" onclick={copyLink}>
  <svg aria-hidden="true" focusable="false"><!-- icon --></svg>
</IconButton>
<Tooltip triggerId="copy-link" label="Copy link" aria-hidden="true" />
```

Pass the translated string from the application in both places. Test that
the button is announced as "Copy link, button", the tooltip appears on
keyboard focus and stays while hovered, and Escape hides it without moving
focus. Placement comes from the theme's anchor positioning, so check it
near viewport edges.

### 6. Carry the themes across

daisyUI and Lily share much of their theme vocabulary. Both switch themes
with `data-theme`, and Lily themes use the same colour pair names, such as
`--color-primary` with `--color-primary-content` and `--color-base-100` with
`--color-base-content`, plus radius tokens such as `--radius-box` and
`--radius-field`. The Lily repository's `themes/` folder also contains files
named after several daisyUI themes, such as `cupcake.css`, `dracula.css`,
and `nord.css`. Compare values before assuming they match.

- For each theme the product offers, pick a Lily theme or move the values
  from the `@plugin "daisyui/theme"` block into a Lily brand overlay.
- Keep each background and content pair together and check contrast.
- Replace `theme-controller` inputs with ThemeSelect or the picker helper,
  and keep any stored preference.

### 7. Decide what Tailwind keeps

If Tailwind stays, follow Lily's Tailwind v4 pattern: declare the layer
order before imports, import the Lily theme with `layer(lily)`, and map
Lily tokens into Tailwind with `@theme inline`, so `bg-primary` follows the
active Lily theme. Lily packages contain no Tailwind classes, so no
`@source` entry is needed for them. Do not `@apply` Lily base classes,
which are not utilities.

If Tailwind goes, replace each utility cluster with a named class in product
CSS. Either way, check that utilities do not remove focus indicators or
shrink targets below the size the theme provides.

### 8. Verify and remove daisyUI

Run type checks, component tests, the production build, and a keyboard pass
after each slice. Check 200% zoom, 320 CSS pixel reflow, forced colours,
reduced motion, and every offered theme. Verify screen reader output where
names or roles changed.

Search again for daisyUI class names, `data-tip`, hidden toggle inputs, and
`@plugin "daisyui"`. Remove the plugin block once no class depends on it,
then the package, and update the lockfile with the existing package manager.
Measure the compiled CSS before and after rather than assuming a saving.

## Output format

For an implementation, deliver the change and summarize the verification.
For a plan, order slices with CSS-only interactions first, then forms, then
display components, then themes. For a review, list behavior gaps first.

```text
daisyUI classes and the mechanism behind them (checkbox, radio, focus, details, dialog)
Lily component or composition, binding, and state owner
Defects fixed on purpose, with the test that proves each
Theme tokens and Tailwind utilities kept, mapped, or replaced
Before and after checks: keyboard, names, FormData, themes, and zoom
Unresolved gaps and rollback
```

## Ground rules

- Treat class names as appearance; derive behavior from what the control means.
- Keep labels, tooltips, and messages in application text; Lily ships none.
- Verify each Lily component and prop in the installed binding.
- Fix accessibility defects deliberately and record them as changes.
- Keep daisyUI and Lily working side by side until each slice is done.

## Self-check before answering

- Does any hidden checkbox or radio still hold state that a component now owns?
- Does every icon-only control have an accessible name that is not a tooltip?
- Do tabs, menus, and drawers now support the keys their roles promise?
- Does every offered theme still apply, with contrast checked for each pair?
- Do forms submit the same fields and values as before?
- Which daisyUI classes and plugin settings remain, and why?

## Common pitfalls

- Mapping `menu` to Lily Menu when the list is page navigation.
- Keeping radio tabs styled as tabs, so screen readers still announce radios.
- Treating a `data-tip` tooltip as the control's accessible name.
- Importing a Lily theme outside a cascade layer and watching it beat Tailwind utilities.
- Assuming a Lily theme with a daisyUI name has identical values.
- Removing the plugin while a content-managed page still uses daisyUI classes.

## Example prompt

> Our SvelteKit dashboard uses daisyUI drawers, radio tabs, and tooltips.
> Replace them with Lily Svelte components, keep Tailwind for layout, and
> keep our three themes. Show that the drawer traps focus, tabs use arrow
> keys, and every icon button has a name.

## Learn more

- [daisyUI components](https://daisyui.com/components/) and [daisyUI themes](https://daisyui.com/docs/themes/) describe the classes and theme blocks being replaced.
- [Tailwind CSS](https://tailwindcss.com/docs) covers layers, `@theme`, and `@plugin`.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog; its repository's `docs/migrating/daisyui.md` holds the generated daisyUI mapping.
- [[lily-design-system-svelte]], [[lily-design-system-react]], [[lily-design-system-vue]], and [[lily-design-system-html]] cover the target bindings.
- [[ui-framework-from-flowbite-into-lily]], [[ui-framework-from-bootstrap-into-lily]], and [[ui-framework-from-base-ui-into-lily]] cover related source libraries.
- [[accessibility-testing]], [[screen-reader-testing]], and [[visual-testing]] cover complementary checks.
