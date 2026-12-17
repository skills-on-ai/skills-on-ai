---
name: ui-framework-from-bootstrap-into-lily
description: Use when replacing Bootstrap 5 classes, data-bs-* JavaScript plugins, Sass variables, or wrappers such as React-Bootstrap with Lily Design System, or reviewing such a migration for behavior, accessibility, and styling. Unlike [[ui-framework-from-base-ui-into-lily]], the source is a stylesheet plus imperative plugins rather than components; use [[lily-design-system-html]], [[lily-design-system-react]], [[lily-design-system-svelte]], or [[lily-design-system-vue]] for the target binding, and [[ui-framework-from-daisyui-into-lily]] for a Tailwind class library.
---

# UI Framework from Bootstrap into Lily

Replace Bootstrap 5 markup, plugins, and utilities with Lily Design System
components and product CSS. Bootstrap couples three things that Lily keeps
apart: component classes such as `.modal` and `.btn`, JavaScript plugins
wired through `data-bs-*` attributes, and a large utility vocabulary for
spacing, colour, display, and grid. Lily supplies semantics and behavior,
a theme supplies appearance, and the application supplies layout and text.

Lily publishes its own mapping in `MIGRATING-FROM-BOOTSTRAP.md` at the root
of the Lily repository, generated from `docs/migrating/bootstrap.tsv`. Use
that table as the starting candidate list and this skill as the method for
proving each replacement. For an implementation request, change the code and
run the checks. For a plan or review, use the same steps to find decisions
and missing evidence. Keep the server templates, routing, and host framework
unless changing them is in scope.

## Input required

- The pages or templates in scope, their partials, custom CSS, and tests.
- The Bootstrap version, how it is loaded (CDN bundle, npm, or Sass build),
  and any wrapper library such as React-Bootstrap, reactstrap, ng-bootstrap,
  or BootstrapVue.
- The Lily target: plain HTML snippets or a framework binding, plus the
  chosen theme or the decision to write product CSS.
- Supported browsers, zoom and reflow requirements, languages, and the
  production content security policy.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions, in one batch.

1. Which pages, journeys, or components are in scope for this slice?
2. Which Lily binding should the result use, or is the target plain HTML?
3. Should the current Bootstrap look survive, or will a Lily theme replace it?
4. Which `.btn`, `.form-*`, or `data-bs-*` selectors do tests, analytics, or other teams rely on?
5. Is dark mode through `data-bs-theme` in use, and must it carry over?

## Method

### 1. Inventory classes, plugins, and Sass together

Bootstrap usage hides in markup, scripts, and the stylesheet build. Search
all three. Adapt these read-only searches to the source tree.

```sh
rg -n 'bootstrap(\.bundle)?(\.min)?\.(js|css)|from .bootstrap|@import .*bootstrap|@use .*bootstrap'
rg -n 'data-bs-(toggle|target|dismiss|backdrop|keyboard|spy|theme)|new bootstrap\.|getOrCreateInstance'
rg -n '\.(show|hide|hidden|shown)\.bs\.|react-bootstrap|reactstrap|ng-bootstrap|bootstrap-vue'
rg -n 'class="[^"]*\b(btn|card|modal|dropdown|nav|form-(control|select|check)|alert|badge|row|col)\b'
rg -n '\$(primary|enable-|grid-breakpoints|spacer)|--bs-[a-z-]+' --glob '*.{scss,sass,css}'
```

Record each plugin instance and how it starts: declaratively through
`data-bs-toggle`, or imperatively through `new bootstrap.Tooltip(el)`.
Tooltips and popovers are opt-in in Bootstrap 5 and need explicit
initialisation, so a page may contain tooltip markup that never runs.
Record event listeners on `show.bs.*`, `hide.bs.*`, and their `shown` and
`hidden` pairs, because application logic often hangs off them.

### 2. Capture the journey before replacing it

Bootstrap modals are `div` elements that the plugin turns into dialogs at
runtime. Record the accessible name, role, focus order, Escape behavior,
and where focus lands after closing. Do this for the resting state, a
second opening, a static backdrop, and a validation failure. Submit each
form and keep the FormData as a fixture.

Write a regression test that queries by role and name, not by `.modal` or
`.btn-primary`. Note known defects, such as a dropdown of links exposed as
a menu, and agree whether the migration fixes them.

### 3. Map each Bootstrap component to Lily

Start from `MIGRATING-FROM-BOOTSTRAP.md`, then open each Lily component's
contract under `components/<slug>/` in the Lily repository, and the
binding's own source for props. Verified candidates:

- **`.btn` and `.btn-group`.** Lily Button and ButtonGroup. An icon-only
  button is IconButton with a required label. A link styled as a button
  stays an anchor. `.btn-check` toggles become ToggleButton, CheckboxInput,
  or RadioGroup, depending on what is submitted.
- **`.modal`.** Dialog, or AlertDialog for a confirmation that must be
  acknowledged. Lily uses the native `dialog` element. `data-bs-backdrop="static"`
  with `data-bs-keyboard="false"` maps to Lily's `dismissible` set to false.
- **`.offcanvas`.** Drawer or Sheet when the background must become inert.
  Persistent side navigation is ordinary layout, not an overlay.
- **`.dropdown`.** DropdownMenu only for a set of actions. A list of links is
  navigation, and a choice of value is Select or Listbox.
- **`.collapse` and `.accordion`.** Collapsible, Details, or AccordionList with
  AccordionListItem. Native `details` elements sharing a `name` give exclusive
  expansion without the `data-bs-parent` script.
- **`.nav-tabs` and `.nav-pills` with tab panes.** TabBar, TabBarButton, and
  TabPanel. Pills that link to other pages are navigation, not tabs.
- **`.navbar`.** Header with NavigationMenu. The collapse toggler becomes a
  disclosure button that your CSS shows at narrow widths.
- **`.breadcrumb` and `.pagination`.** BreadcrumbNav and PaginationNav with
  their list, list item, and link parts.
- **`.alert`, `.toast`, `.badge`.** Alert with `type` for severity, Toast or
  Sonner for transient messages, and Badge or Tag for status text.
- **`.card` and `.list-group`.** Card and CollectionList. Header, body, and
  footer classes become ordinary content inside them.
- **`.progress` and `.spinner-*`.** Progress, ProgressBar, ProgressSpinner, or
  Loading, each with an accessible name or adjacent status text.
- **`.placeholder`.** Skeleton, with the wait announced elsewhere.
- **`.tooltip` and `.popover`.** Tooltip and Popover. Neither needs Popper,
  because Lily uses the Popover API and theme CSS for placement.
- **Scrollspy.** ContentsNav. Highlighting the current section is a separate
  enhancement that you add and test.
- **Forms.** TextInput, TextAreaInput, Select, CheckboxInput, RadioGroup,
  InputGroup, and SwitchButton for `.form-switch`, composed inside Field with
  Label, Hint, and ErrorMessage. `.form-floating` has no Lily primitive; use
  a persistent visible label.
- **Layout.** Container and Grid exist, but Lily has no column, breakpoint,
  or spacing classes. `.row` and `.col-md-6` become product CSS.
- **Utilities with meaning.** `.visually-hidden` becomes ScreenReaderSpan.
  `.d-none` that hides content from everyone becomes the `hidden` attribute.

Classify every use as a direct Lily component, a composition, a native
element, a local adapter, or a gap. Carousel exists in Lily, but Lily's
daisyUI guide recommends a grid of cards instead; raise that as a product
decision rather than converting silently.

### 4. Replace plugin wiring with component state

Bootstrap plugins are controlled through attributes and instances:
`data-bs-target` points at an ID, and `bootstrap.Modal.getOrCreateInstance(el).hide()`
closes it from script. In Lily, a framework binding owns state through a
prop such as `open`, and the HTML snippets rely on the native element:
`showModal()` and `close()` for a dialog, and the Popover API for popups.

List every listener on Bootstrap events and decide its new owner. A
`hide.bs.modal` handler that calls `preventDefault()` to guard unsaved
changes is a veto, so it needs an explicit equivalent, such as a
non-dismissible dialog with its own confirmation path. A `hidden.bs.modal`
handler that resets a form must still run after the Lily close.

Delete plugin initialisation only when no element of that kind remains.
Removing the bundle while one tooltip still calls `new bootstrap.Tooltip`
throws at load and can stop later scripts.

### 5. Work through a modal conversion

This Bootstrap 5 modal renames a file. The plugin adds `role="dialog"`,
`aria-modal`, focus handling, and the backdrop at runtime.

```html
<button type="button" class="btn btn-primary"
  data-bs-toggle="modal" data-bs-target="#rename">Rename</button>

<div class="modal fade" id="rename" tabindex="-1"
  aria-labelledby="rename-title" aria-hidden="true">
  <div class="modal-dialog"><div class="modal-content">
    <form method="post" action="/files/rename">
      <div class="modal-header">
        <h2 class="modal-title fs-5" id="rename-title">Rename file</h2>
        <button type="button" class="btn-close" data-bs-dismiss="modal"
          aria-label="Close"></button>
      </div>
      <div class="modal-body">
        <label class="form-label" for="name">New name</label>
        <input class="form-control" id="name" name="name" required>
      </div>
      <div class="modal-footer">
        <button type="button" class="btn btn-secondary"
          data-bs-dismiss="modal">Cancel</button>
        <button type="submit" class="btn btn-primary">Save</button>
      </div>
    </form>
  </div></div>
</div>
```

The Lily HTML version uses the `dialog` snippet from
`@lilydesignsystem/html-headless`, named by its visible heading with
`aria-labelledby` and no `aria-label`. Include that snippet's behavior script,
which handles Escape and the native cancel event. The page opens and closes
the dialog itself.

```html
<button class="button" type="button" id="rename-open">Rename</button>

<dialog class="dialog" id="rename" tabindex="-1"
  aria-labelledby="rename-title" aria-modal="true">
  <form method="post" action="/files/rename">
    <h2 id="rename-title">Rename file</h2>
    <div class="field">
      <label class="label" for="name">New name</label>
      <input class="text-input" id="name" name="name" required>
    </div>
    <button class="button" type="button" id="rename-cancel">Cancel</button>
    <button class="button" type="submit">Save</button>
  </form>
</dialog>

<script>
  const rename = document.getElementById("rename");
  document.getElementById("rename-open")
    .addEventListener("click", () => rename.showModal());
  document.getElementById("rename-cancel")
    .addEventListener("click", () => rename.close());
</script>
```

The separate close icon is gone because Cancel and Escape cover it; keep
one if research shows people need it, with its own translated name. Test
that Tab stays inside, Escape closes, focus returns to Rename, a required
field blocks submission, and the posted body matches the Bootstrap version.
In a framework binding, the same change is Lily Dialog with an `open`
prop and an `onChange` callback, as its component source documents.

### 6. Rebuild forms and validation

Bootstrap validation relies on `.was-validated`, `.is-invalid`, and
`.invalid-feedback`, often with `novalidate` and a script. The message is
frequently a sibling that is not connected to the control. Compose Lily
Field, Label, Hint, and ErrorMessage, link the message with
`aria-describedby`, set `aria-invalid` on the control, and add an
ErrorSummary on submit for long forms. Keep server-side validation, and
compare the submitted payload before and after.

### 7. Move styling from utilities and Sass to themes and product CSS

Bootstrap appearance comes from three layers: Sass variables such as
`$primary` and `$enable-rounded`, CSS custom properties such as `--bs-primary`
and `--bs-body-bg`, and utility classes such as `mt-3`, `d-flex`, `text-muted`,
and `w-100`. Lily has none of these utilities.

- Choose a Lily theme from the `@lilydesignsystem/themes` package or the
  Lily repository's `themes/` folder, or write product CSS against Lily's base
  classes (`.button`, `.dialog`, `.text-input`).
- Translate brand values from Sass variables into the theme's tokens, such as
  `--color-primary` with `--color-primary-content`, keeping each pair together.
- Replace each utility cluster with a named class in product CSS, as Lily's
  sign-in card example does with `.sign-in-card`. Repeated clusters reveal the
  layout primitives your product needs.
- Replace `data-bs-theme="dark"` with a Lily theme on `data-theme` and a
  ThemeSelect or theme picker if users choose it.
- Replace Bootstrap Icons font classes (`bi bi-*`) with inline SVG marked
  `aria-hidden="true"`, or Lily Icon, and give the control the name.

Test each converted page beside unconverted ones. Bootstrap's Reboot resets
element styles globally, so removing it changes headings, lists, and form
controls you did not touch.

### 8. Verify and remove Bootstrap

Run the tests, the production build, and a keyboard pass after each slice.
Check 200% and 400% zoom, 320 CSS pixel reflow, forced colours, and reduced
motion. Verify screen reader output where names, roles, or announcements
changed. Lily has not been independently audited, so report the checks you
ran rather than claiming conformance.

Search again for Bootstrap classes, `data-bs-*`, `--bs-*`, Sass imports, and
wrapper packages. Remove the JavaScript bundle first, then Reboot and the
CSS, then the Sass dependency, and update the lockfile with the existing
package manager. Remove Popper only if nothing else uses it.

## Output format

For an implementation, deliver the change and summarize the verification.
For a plan, order slices with interactive plugins first, then forms, then
structure, then utilities. For a review, list the highest-impact gaps first.

```text
Bootstrap component, classes, and data-bs-* wiring
Plugin events and the application logic attached to them
Lily component or composition, binding, and state owner
Utilities and Sass values moved to theme tokens or product CSS
Before and after checks: keyboard, focus return, FormData, and zoom
Intentional differences, unresolved gaps, and rollback
```

## Ground rules

- Treat the migration as semantic, not a class rename.
- Keep labels, hints, and errors in application text; Lily ships none.
- Use Lily component names and props verified in the installed binding.
- Remove Bootstrap JavaScript before its CSS, and only when nothing calls it.
- Keep each slice shippable with Bootstrap and Lily side by side.

## Self-check before answering

- Does every former `data-bs-toggle` still open the right thing by keyboard?
- Did every `hide.bs.*` veto and `hidden.bs.*` reset get a new owner?
- Do forms submit the same fields and values as before?
- Is each Bootstrap utility replaced by a theme token or a named product class?
- Is any navigation now exposed as a menu, or any menu as plain links?
- Which Bootstrap files, Sass imports, and packages remain, and why?

## Common pitfalls

- Copying `.btn-primary` and spacing utilities onto Lily markup and expecting a theme to honour them.
- Converting a dropdown of page links to DropdownMenu and losing link semantics.
- Dropping a `hide.bs.modal` guard and losing unsaved work.
- Removing Reboot and treating every resulting visual change as a regression in the converted component.
- Using a floating label as the only label when Lily expects a persistent one.
- Leaving `aria-hidden="true"` from the old modal markup on the new dialog.

## Example prompt

> Replace the Bootstrap modal, dropdowns, and tabs on our account settings
> page with Lily in plain HTML. Keep the current colours through a theme,
> remove the utility classes, and show that the form payload, Escape, and
> focus return are unchanged. List any Bootstrap plugin still loaded.

## Learn more

- [Bootstrap documentation](https://getbootstrap.com/docs/5.3/getting-started/introduction/) covers components, JavaScript plugins, utilities, and Sass customisation.
- [Bootstrap modal](https://getbootstrap.com/docs/5.3/components/modal/) documents the data attributes, options, and events being replaced.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog; its repository's `MIGRATING-FROM-BOOTSTRAP.md` holds the generated Bootstrap mapping.
- [[lily-design-system-html]], [[lily-design-system-react]], [[lily-design-system-svelte]], and [[lily-design-system-vue]] cover the target bindings.
- [[ui-framework-from-base-ui-into-lily]], [[ui-framework-from-daisyui-into-lily]], and [[ui-framework-from-flowbite-into-lily]] cover related source libraries.
- [[accessibility-testing]], [[screen-reader-testing]], and [[visual-testing]] cover complementary checks.
