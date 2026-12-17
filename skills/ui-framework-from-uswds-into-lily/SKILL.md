---
name: ui-framework-from-uswds-into-lily
description: Use when replacing the U.S. Web Design System (@uswds/uswds, usa- BEM classes, utility classes, Sass theme settings, and auto-initialised JavaScript) with Lily Design System, or reviewing such a conversion for forms, required federal site elements, and accessibility. Distinct from [[ui-framework-from-govuk-frontend-into-lily]], which converts a UK macro-based system, and from [[ui-framework-from-base-ui-into-lily]], which covers React primitives. Use [[lily-design-system-html]], [[lily-design-system-react]], or another Lily binding skill for the target itself.
---

# UI Framework from USWDS into Lily

Replace U.S. Web Design System components with Lily Design System
components while keeping what people can do on each page. USWDS ships
HTML patterns with `usa-` BEM classes, a large utility class vocabulary,
a Sass theme configured through settings, and one JavaScript bundle
that finds and enhances components on page load. Lily ships headless
markup with kebab-case class hooks and no utilities, and leaves
appearance to a theme.

For an implementation request, change the code and run the checks. For
a plan or review, use the same method to identify decisions and missing
evidence. Keep routing, data access, the content management system, and
the host framework stable unless changing them is in scope.

## Input required

- The templates or components, Sass entry point, compiled CSS, scripts,
  and asset folders (fonts, images, icon sprite) that use USWDS.
- The resolved `@uswds/uswds` version, any wrapper library such as
  `@trussworks/react-uswds`, the target Lily binding, and its version.
- The agency's rules for the official banner, identifier, and required
  footer links, and who owns them.
- The supported browsers, assistive technologies, languages, and the
  production content security policy.
- The pages in scope and the behaviour that must survive.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions that change
the work, in one batch.

1. Which pages or journeys are in scope, and in what order?
2. Which Lily binding should the result use: HTML, React, or another?
3. Should the USWDS look stay through a Lily theme, or is an agency theme part of the change?
4. Which required elements, such as the banner and identifier links, are set by agency policy?
5. Which differences are intentional, and who approves the accessibility results?

## Method

### 1. Find the real dependency boundary

Start with `package.json`, the lockfile, the Sass entry point, the
compile configuration, and the layout that loads the scripts. Adapt
these read-only searches to the source tree.

```sh
rg -n '@uswds/uswds|@uswds/compile|uswds-core|uswds\.min\.js|uswds-init'
rg -n '@trussworks/react-uswds|from "@trussworks'
rg -n 'class="[^"]*usa-|className="[^"]*usa-'
rg -n 'data-open-modal|data-close-modal|data-force-action|data-allow-multiple|data-position'
rg -n '\b(margin|padding)-(x|y|top|bottom|left|right)-[0-9]|\b(tablet|desktop|mobile-lg):|\bgrid-col-|\bbg-primary'
rg -n '\$theme-[a-z-]+|@use "uswds-core" with'
```

Treat matches as leads. USWDS markup is often pasted from the
documentation, so class searches matter more than imports. Record the
icon sprite path, the theme settings file, and any page that adds
components after load, because the bundle only enhances what it finds.

### 2. Capture the enhanced DOM before replacing it

Several USWDS components rewrite their markup when the script runs. The
combo box enhances a `select`, the date picker enhances a text input,
and the accordion, header menu, modal, and tooltip add attributes and
wrappers. Capture the rendered DOM and accessibility tree, not only the
source HTML.

Pick one complete journey. Record headings, landmarks, each field's
accessible name and description, validation messages, focus after
submission, opened and closed states, and the submitted data. Test with
JavaScript disabled, since USWDS hides some content while the
`usa-js-loading` class is present.

USWDS conventions to capture explicitly:

- An accordion allows one open panel unless `data-allow-multiple` is set.
- A modal with `data-force-action` cannot be dismissed by Escape or the overlay.
- A memorable date asks for month, day, and year in that order.
- An alert's urgency is set by its role and modifier, not only its colour.

### 3. Map each USWDS component to Lily

Verify each slug in the Lily catalog and the chosen binding.

- **Banner and identifier** to `government-banner` (with its toggle
  script) and `government-identifier`. The official wording is your
  content.
- **Header, navigation, footer, side navigation, in-page navigation, and
  skip navigation** to `header`, `navigation-menu`, `footer`,
  `section-nav`, `contents-nav`, and `skip-link`. Mega menus and
  the mobile menu need checking against `navigation-menu` and
  `hamburger-menu`.
- **Breadcrumb and pagination** to `breadcrumb-nav` and `pagination-nav`
  with their families.
- **Button and button group** to `button` and `button-group`. Variant
  modifiers become theme or product CSS. `usa-button--unstyled` that
  navigates should be a link.
- **Form group, label, hint, and error message** to `field`, `label`,
  `hint`, and `error-message`; inputs to `text-input`, `email-input`,
  `tel-input`, `number-input`, `text-area-input`, or `select`.
- **Input prefix and suffix, input mask, and character count** to
  `input-group`, `input-with-mask`, and
  `text-area-input-with-character-counter`.
- **Checkbox, radio, and their tile variants** to `checkbox-input` and
  `radio-input` inside `checkbox-group` or `radio-group`, with
  `fieldset`. Tiles are styling.
- **Combo box** to `combobox` or, for a short list, a native `select`.
- **Date picker and date range picker** to `date-input`, `date-range`,
  or the Lily date-time picker helper package for your binding.
  **Memorable date** to `date-field` with `order: "mdy"`.
- **Time picker, range, file input, and search** to `time-picker-input`
  or `time-input`, `range-input`, `file-input` or `file-upload`, and
  `search-input`.
- **Validation checklist** to `validation-list` with `validation-list-item`.
- **Alert and site alert** to `alert` with `type` of info, success,
  warning, or error, or to `announcement-banner` for a site-wide notice.
  The emergency variant has no Lily type; use product CSS and keep the
  wording explicit.
- **Accordion** to `accordion-list` with `accordion-list-item`. To keep
  one-open behaviour, give every item the same `name`, which native
  `details` uses for exclusive groups; check browser support.
- **Modal** to `dialog` or `alert-dialog`. A forced-action modal maps to
  a non-dismissible dialog where the binding supports it.
- **Card, collection, summary box, step indicator, process list, tag,
  tooltip, icon list, and hero** to `card`, `collection-list`,
  `summary-box`, `step-list` with `step-list-item`, an ordered list or
  `step-list`, `tag`, `tooltip`, `icon-list`, and `hero`.
- **Table** to `table`, or `data-table` for a sortable or navigable grid.
  Compare sort announcements with the USWDS sortable table.
- **Language selector** to the Lily locale picker helper for the binding.
- **Social Security number fields** to
  `united-states-social-security-number-input` from the Lily identifiers
  package for the binding. Check masking and validation rules first.

### 4. Work through a form field with an error

This USWDS source shows an email field in its error state.

```html
<div class="usa-form-group usa-form-group--error">
  <label class="usa-label usa-label--error" for="email">Email address</label>
  <div class="usa-hint" id="email-hint">We will send your receipt here</div>
  <span class="usa-error-message" id="email-error" role="alert">Enter an email address</span>
  <input class="usa-input usa-input--error" id="email" name="email" type="email"
    autocomplete="email" aria-describedby="email-hint email-error">
</div>
```

Here is the Lily HTML version, using the class hooks the Lily themes
style. The theme draws the invalid state from `aria-invalid="true"`.

```html
<div class="field" data-state="invalid">
  <label class="label" for="email">Email address</label>
  <p class="hint" id="email-hint">We will send your receipt here</p>
  <p class="error-message" id="email-error" role="alert">
    <span class="screen-reader-span">Error: </span>Enter an email address
  </p>
  <input class="email-input" id="email" name="email" type="email"
    autocomplete="email" aria-describedby="email-hint email-error"
    aria-errormessage="email-error" aria-invalid="true">
</div>
```

The source marked the error with `usa-input--error` only. The Lily
version also sets `aria-invalid`, which changes what a screen reader
announces; confirm that is intended. Keep the IDs if an error summary
or alert links to the field. For the React binding, check the exported
`Field`, `Label`, `Hint`, `ErrorMessage`, and `EmailInput` props in
`@lilydesignsystem/react-headless` before porting the same structure.

### 5. Replace the USWDS script

The USWDS bundle initialises components on load and adds or removes
`usa-js-loading`. List each behaviour pages rely on: accordion toggling,
banner toggling, header menus, modals, combo box, date picker, tooltip
positioning, character count, input mask, table sorting, and validation.

- Native in Lily: `details`-based accordions, the native `dialog` focus
  trap and Escape, radios, checkboxes, and `select`.
- Lily scripts: the binding's behaviour for the banner toggle, combobox,
  character counter, and dialogs. Check each in the installed binding.
- Local adapters: whatever remains, such as tooltip positioning rules or
  table sorting announcements, each with a test that would allow removal.

Remove `uswds-init.min.js` and `uswds.min.js` only when no page needs
them. Check the content security policy entries that allowed them.

### 6. Transfer styling

Start from `themes/united-states-web-design-system.css`, an independent
Lily theme that styles Lily class hooks, not `usa-` classes.

- Translate settings passed through `@use "uswds-core" with (...)`, such
  as `$theme-color-primary: "blue-60v"` and `$theme-font-type-sans`, into
  the theme's CSS custom properties or a small brand overlay.
- Replace utility classes (`margin-top-2`, `padding-x-1`, `bg-primary`,
  `text-base-dark`, `font-sans-lg`, `display-flex`) with product CSS.
  Lily has no utilities. Inventory them per page first; they are often
  most of the styling.
- Replace layout grid classes (`grid-container`, `grid-row`, `grid-col-6`,
  and responsive prefixes such as `tablet:`) with product CSS or
  `grail-layout` where the page shape fits.
- Replace `usa-sr-only` with `screen-reader-span`.
- Replace the icon sprite (`usa-icon` with `<use>` references) with
  `icon` or inline SVG, keeping decorative icons hidden from assistive
  technology.
- Move fonts and images out of the USWDS asset paths into your own,
  and update `$theme-font-path` and `$theme-image-path` consumers.

Test 200% and 400% zoom, a 320 CSS pixel viewport, forced colours, and
long translated labels.

### 7. Verify and retire USWDS

Run type checks, component tests, and browser tests after each slice.
Compare rendered DOM, accessibility tree, focus traces, and payloads
with the captured source. Confirm the banner, identifier, and required
links still meet agency policy.

Search again for `usa-` classes, utilities, `data-` hooks, Sass
settings, compile tasks, copied assets, and wrapper imports. Remove
`@uswds/uswds` and `@uswds/compile` with the existing package manager
only when every page and build is free of them.

## Output format

For an implementation, deliver the change and summarise the verification.
For a plan, order slices by page and risk. For a review, report the
highest-impact gaps first. Use one entry per component.

```text
USWDS component, class, or data- hook / pages using it
Source behaviour from the enhanced DOM and evidence
Lily slug and binding, native element, or local adapter
Utilities and settings replaced, script ownership
Before and after checks, including error, keyboard, and no-JavaScript paths
Intentional differences, unresolved gaps, policy sign-off, and rollback
```

## Ground rules

- Keep required federal site elements unless their owner approves a change.
- Keep field names, IDs, and submitted values stable.
- Keep all visible and visually hidden text in application content.
- Use APIs and class hooks verified in the installed Lily version.
- Report untested assistive technologies and browsers explicitly.

## Self-check before answering

- Did the comparison use the enhanced DOM rather than the source HTML?
- Does each accordion keep its one-open or many-open behaviour?
- Can a forced-action modal still not be dismissed by accident?
- Do both builds submit the same names and values, including date parts?
- Which `usa-` classes, utilities, settings, and assets remain, and why?

## Common pitfalls

- Comparing against source HTML that the USWDS script rewrites at load.
- Losing hundreds of utility classes' layout when no stylesheet defines them.
- Turning an exclusive accordion into independent panels.
- Changing month, day, year order on a memorable date.
- Removing the banner or identifier as decoration.
- Treating a matching screenshot as proof of keyboard or screen reader parity.

## Example prompt

> Convert our benefits eligibility pages from USWDS HTML to Lily HTML
> with the USWDS theme. Keep the banner, identifier, form field names,
> and one-open accordions. Replace the utility classes with page CSS and
> show that the date picker and combo box still work by keyboard.

## Learn more

- [U.S. Web Design System components](https://designsystem.digital.gov/components/overview/) documents the source markup and behaviour.
- [USWDS settings](https://designsystem.digital.gov/documentation/settings/) and [utilities](https://designsystem.digital.gov/utilities/) describe the Sass theme and utility classes to replace.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog. Check it against the installed package.
- [[lily-design-system-html]], [[lily-design-system-react]], and [[lily-design-system-web-components]] cover target bindings.
- [[ui-framework-from-govuk-frontend-into-lily]] covers a related government system.
- [[accessibility-testing]], [[screen-reader-testing]], and [[web-content-accessibility-guidelines]] cover complementary checks.
