---
name: ui-framework-from-web-awesome-into-lily
description: Use when replacing Web Awesome or Shoelace web components (wa-* or sl-* tags) with Lily Design System, or reviewing such a migration for behavior, form participation, accessibility, and styling. The source is shadow-DOM custom elements styled through parts, slots, and --wa-* tokens, so the natural target is [[lily-design-system-web-components]], with [[lily-design-system-react]], [[lily-design-system-svelte]], or [[lily-design-system-vue]] when the app has a framework; see [[ui-framework-from-base-ui-into-lily]] for headless React primitives.
---

# UI Framework from Web Awesome into Lily

Replace Web Awesome elements with Lily Design System components. Web
Awesome, the successor to Shoelace, ships custom elements such as
`<wa-button>`, `<wa-dialog>`, and `<wa-select>`. They render inside a shadow
root, take content through named slots, announce state with `wa-*` events,
take part in forms as form-associated custom elements, and are styled
through `--wa-*` design tokens, `::part()` selectors, and custom states.

Lily's web components binding, `@lilydesignsystem/web-components-headless`,
also uses custom elements (`<lily-button>`, `<lily-dialog>`), but they render
in the light DOM with no CSS: the real `button`, `input`, or `dialog` is an
ordinary child that any stylesheet can reach. That difference drives most of
the work. Slots, parts, and shadow-scoped tokens have no Lily equivalent, and
selectors that could not reach inside a component now can.

For an implementation request, change the code and run the checks. For a
plan or review, use the same steps to find decisions and missing evidence.
Keep the host framework, routing, and data access unless changing them is
in scope.

## Input required

- The pages or components in scope, stylesheets that use `::part()`,
  `--wa-*` tokens, or custom states, scripts that listen for `wa-*` events,
  and tests.
- The Web Awesome or Shoelace version, how it loads (CDN autoloader, npm
  imports, or a hosted project kit), and whether any Pro components are used.
- The Lily target: web components, or a framework binding if the app has one.
- Supported browsers, server rendering, languages, and the production
  content security policy, which matters for a CDN loader.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions, in one batch.

1. Which pages or components are in scope for this slice?
2. Should the result use Lily web components or a framework binding?
3. Should the current Web Awesome theme's look survive, or move to a Lily theme?
4. Which events, slots, parts, or form field names do other code or teams depend on?
5. Are Pro components in use, and is replacing them in scope?

## Method

### 1. Find tags, loaders, events, and styling hooks

Web Awesome usage appears as tags in markup, loader scripts, event names,
and CSS. Shoelace code uses `sl-` where Web Awesome uses `wa-`. Adapt these
read-only searches to the source tree.

```sh
rg -n '@awesome\.me/webawesome|@shoelace-style/shoelace|webawesome\.loader|setBasePath|data-webawesome'
rg -n '<(wa|sl)-[a-z-]+' --glob '*.{html,js,ts,jsx,tsx,vue,svelte,astro,njk}'
rg -n "(wa|sl)-(show|hide|after-show|after-hide|request-close|input|change|select|tab-show)|detail\.source"
rg -n '::part\(|:state\(|--(wa|sl)-[a-z-]+|wa-theme-|wa-(dark|light|invert)' --glob '*.{css,scss}'
rg -n 'data-dialog=|slot="(footer|label|header-actions|prefix|suffix|start|end)"'
```

Record for each element: its attributes, slotted content, events listened
for, parts styled, and whether it sits inside a form. Note any declarative
wiring such as `data-dialog="open some-id"`, which opens a dialog without
script and disappears with Web Awesome.

### 2. Capture the journey before replacing it

Record the accessible name, role, focus order, Escape behavior, and form
payload. Shadow DOM changes what tools see: check names in the browser's
accessibility tree, not only in the light-DOM markup. Submit each form and
keep the FormData as a fixture, because form-associated elements and native
controls can differ in what they submit when empty, disabled, or reset.

Write a regression test that queries by role and name. Avoid queries that
pierce shadow roots, since the Lily version has none and the test should
pass against both.

### 3. Map Web Awesome elements to Lily

Lily's web components register `lily-<slug>` tags for the slugs under
`components/` in the Lily repository; check the binding's `index.ts` for the
exact tag before using it. Verified candidates:

- **`wa-button`, `wa-button-group`.** Button and ButtonGroup. An icon-only
  button becomes IconButton with a required label. A `wa-button` with `href`
  is a link and stays an anchor.
- **`wa-dialog`, `wa-drawer`.** Dialog, AlertDialog, Drawer, or Sheet. Lily
  uses the native `dialog` with `showModal()`.
- **`wa-dropdown` with `wa-dropdown-item`.** DropdownMenu with MenuItem for
  actions; navigation links are a `nav`.
- **`wa-popover`, `wa-tooltip`, `wa-popup`.** Popover, Tooltip, and Popup.
- **`wa-tab-group`, `wa-tab`, `wa-tab-panel`.** TabBar, TabBarButton, and TabPanel.
- **`wa-details`, `wa-accordion`.** Details, or AccordionList with AccordionListItem.
- **Form controls.** `wa-input` to TextInput, `wa-textarea` to TextAreaInput,
  `wa-select` with `wa-option` to Select with Option, `wa-combobox` to
  Combobox, `wa-checkbox` to CheckboxInput, `wa-checkbox-group` to
  CheckboxGroup, `wa-radio-group` to RadioGroup, `wa-switch` to SwitchButton,
  `wa-slider` to RangeInput or Slider, `wa-number-input` to NumberInput,
  `wa-color-picker` to ColorInput, `wa-rating` to FiveStarRatingRadioGroup,
  `wa-otp-input` to OneTimePasswordInput, and `wa-file-input` to FileInput or
  FileUpload. Compose each in Field with Label, Hint, and ErrorMessage.
- **Feedback.** `wa-callout` to Alert, InformationCallout, or WarningCallout,
  `wa-toast` to Toast or Sonner, `wa-badge` to Badge, `wa-tag` to Tag,
  `wa-spinner` to ProgressSpinner or Loading, `wa-progress-bar` to Progress
  or ProgressBar, `wa-progress-ring` to ProgressCircle, and `wa-skeleton` to
  Skeleton.
- **Structure and media.** `wa-card` to Card, `wa-avatar` to Avatar parts,
  `wa-icon` to Icon, `wa-divider` to Separator, `wa-breadcrumb` to
  BreadcrumbNav, `wa-pagination` to PaginationNav, `wa-tree` to TreeList,
  `wa-split-panel` to Splitter or SplitView, `wa-scroller` to Scroller,
  `wa-carousel` to Carousel, `wa-qr-code` to QrCodeImage, `wa-copy-button` to
  ClipboardCopyButton, `wa-stepper` to StepList, and `wa-timeline` to TimelineList.
- **Gaps.** Formatting and observer utilities such as `wa-format-date`,
  `wa-format-number`, `wa-format-bytes`, `wa-relative-time`, `wa-include`, and
  the observer elements are not interface components. Replace them with
  `Intl` formatting in application code, a `time` element, or the matching
  browser observer API. `wa-comparison` and `wa-zoomable-frame` need a native
  composition or a local adapter.

Classify every use as a direct Lily component, a composition, a native
element, a local adapter, or a gap.

### 4. Replace slots, events, and form participation

- **Slots.** Named slots such as `footer`, `label`, `prefix`, and `suffix`
  become ordinary children or props. A `label` slot holding markup becomes
  a visible heading referenced with `aria-labelledby`, because Lily's
  `label` attribute is a plain string.
- **Events.** `wa-show` and `wa-after-show` become the code that opens the
  component. `wa-hide` is cancelable and its `detail.source` says what asked
  to close; code that vetoes a close needs an explicit replacement, such as
  `dismissible="false"` on `lily-dialog` plus its own confirmation. Lily's
  dialog fires `lily-close` when Escape closes it; removing `open` from script
  is the page's own action and fires no event, so call the same handler there.
  For form controls, listen for native `input` and `change` on the real control.
- **Light dismiss.** `light-dismiss` on `wa-dialog` closes on an overlay click.
  Lily Dialog has no such option. Decide whether it is still wanted, and if
  so, add and test a local handler.
- **Forms.** Web Awesome controls submit through form association. Lily's
  controls are native elements, so the browser submits them directly. Compare
  names, values, unchecked checkboxes, disabled fields, and reset behavior.
  Validation styling moves from `:state(user-invalid)` to the native
  `:user-invalid` and `aria-invalid`, with the message linked by
  `aria-describedby`.

### 5. Work through a confirmation dialog

This Web Awesome source opens and closes a dialog declaratively and closes
on an overlay click.

```html
<wa-button data-dialog="open delete-project">Delete project</wa-button>

<wa-dialog id="delete-project" label="Delete project?" light-dismiss>
  <p>This removes the project for everyone.</p>
  <wa-button slot="footer" data-dialog="close">Cancel</wa-button>
  <wa-button slot="footer" variant="danger" id="confirm-delete">Delete</wa-button>
</wa-dialog>
```

With `@lilydesignsystem/web-components-headless`, `lily-dialog` wraps a
native `dialog`, takes its name from `label`, opens and closes through the
`open` attribute, and returns focus to the opener. `lily-button` renders a
native button whose click bubbles to the host. The page supplies the wiring
that `data-dialog` used to supply; `deleteProject` stands for the
application's own function.

```html
<lily-button data-action="open-delete">Delete project</lily-button>

<lily-dialog id="delete-project" label="Delete project?">
  <p>This removes the project for everyone.</p>
  <lily-button data-action="cancel">Cancel</lily-button>
  <lily-button data-action="confirm">Delete</lily-button>
</lily-dialog>

<script type="module">
  import "@lilydesignsystem/web-components-headless";
  const dialog = document.getElementById("delete-project");
  document.addEventListener("click", async (event) => {
    const action = event.target.closest("[data-action]")?.dataset.action;
    if (action === "open-delete") dialog.setAttribute("open", "");
    if (action === "cancel") dialog.removeAttribute("open");
    if (action === "confirm") {
      await deleteProject();
      dialog.removeAttribute("open");
    }
  });
</script>
```

The overlay-click dismissal is dropped on purpose here; record that. If
the product treats this as an alert dialog, use `lily-alert-dialog`, which
leaves Escape and focus handling to the page. Test that Escape closes, Tab
stays inside, focus returns to Delete project, a failed delete keeps the
dialog open with an error, and a second click on Delete cannot run twice.

### 6. Move styling from tokens, parts, and utilities

Web Awesome appearance comes from a theme stylesheet and `wa-theme-*` class,
colour scheme classes such as `wa-dark`, `--wa-*` tokens, component custom
properties such as `--width` on a dialog, `::part()` rules, custom states
such as `:state(checked)`, and optional layout utilities and native styles.

- Choose a Lily theme, or write product CSS against Lily base classes such as
  `.dialog` and `.button`. Because Lily renders in the light DOM, rules target
  the real element directly; rewrite each `::part(body)` rule as a selector
  on the corresponding child.
- Translate brand values from `--wa-color-*` and related tokens into Lily
  tokens such as `--color-primary` and `--color-primary-content`, keeping
  pairs together.
- Replace `:state(checked)` and similar with native states such as
  `:checked`, `[aria-pressed="true"]`, or `[aria-expanded="true"]`, matched to
  the real DOM.
- Replace `wa-dark` and `wa-light` with Lily themes on `data-theme`.
- Replace layout utilities with named classes in product CSS.
- Replace `wa-icon` with inline SVG or Lily Icon, hidden from assistive
  technology when the control is already named.

Global styles now reach inside components. Check that existing page CSS,
such as a reset or a broad `button` rule, does not restyle Lily controls
unintentionally.

### 7. Verify and remove Web Awesome

Run tests, the production build, and a keyboard pass after each slice.
Check 200% zoom, 320 CSS pixel reflow, forced colours, reduced motion, and
each colour scheme. Verify screen reader output where names or roles
changed. Check server-rendered markup if the app renders on the server.

Search again for `wa-` and `sl-` tags, `wa-*` events, `::part()` rules, and
`--wa-*` tokens. Remove the autoloader or component imports, then the theme
and utility stylesheets, then the package or CDN references, and tighten the
content security policy if a CDN origin is no longer needed. Update the
lockfile with the existing package manager.

## Output format

For an implementation, deliver the change and summarize the verification.
For a plan, order slices with overlays and forms first. For a review, list
behavior and form-payload gaps first.

```text
Web Awesome element, slots, events, and parts in use
Lily component, binding, and state owner
Event and slot translation, including vetoes and light dismiss
Styling moved from tokens, parts, and states to theme or product CSS
Before and after checks: keyboard, focus return, FormData, and colour schemes
Unresolved gaps, dropped behavior, and rollback
```

## Ground rules

- Match behavior, not tag names; an element and its Lily namesake can differ.
- Keep labels and messages in application text; Lily ships none.
- Verify each Lily tag, attribute, and event in the installed binding.
- Preserve form payloads, or migrate their consumers in the same change.
- Keep Web Awesome and Lily side by side until each slice is complete.

## Self-check before answering

- Did every `data-dialog` trigger and `wa-hide` veto get a new owner?
- Does each dialog return focus to its opener after every close path?
- Do forms submit the same fields and values as before?
- Does each `::part()` or `:state()` rule now have a light-DOM equivalent?
- Does existing global CSS now leak into Lily controls?
- Which `wa-` or `sl-` elements, loaders, and stylesheets remain, and why?

## Common pitfalls

- Assuming `lily-dialog` fires an event when script removes `open`.
- Losing a `wa-hide` veto that protected unsaved work.
- Porting `::part()` rules unchanged, where they no longer match anything.
- Comparing form payloads without testing empty, disabled, and reset fields.
- Leaving the CDN loader in place, so removed tags can come back unnoticed.
- Replacing formatting elements with components instead of `Intl` and `time`.

## Example prompt

> Replace the Shoelace dialogs, selects, and tabs in our server-rendered
> admin pages with Lily web components. Keep the current colours, keep the
> form payloads identical, and show which wa-hide guards and light-dismiss
> behaviors were kept, replaced, or dropped.

## Learn more

- [Web Awesome documentation](https://webawesome.com/docs/) covers installation, themes, and the component list.
- [Web Awesome dialog](https://webawesome.com/docs/components/dialog), [customizing](https://webawesome.com/docs/customizing), and [form controls](https://webawesome.com/docs/form-controls) describe the contracts being replaced.
- [Shoelace](https://shoelace.style/) documents the predecessor's `sl-` elements.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog and the web components binding.
- [[lily-design-system-web-components]], [[lily-design-system-react]], [[lily-design-system-svelte]], and [[lily-design-system-vue]] cover the target bindings.
- [[ui-framework-from-base-ui-into-lily]] and [[ui-framework-from-bootstrap-into-lily]] cover related source libraries.
- [[accessibility-testing]], [[screen-reader-testing]], and [[visual-testing]] cover complementary checks.
