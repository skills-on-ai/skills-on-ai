---
name: ui-framework-from-nhsuk-frontend-into-lily
description: Use when replacing NHS.UK frontend (nhsuk-frontend Nunjucks macros, nhsuk- classes, initAll scripts, and Sass) with Lily Design System, or reviewing such a conversion for clinical content, forms, and accessibility. Distinct from [[ui-framework-from-govuk-frontend-into-lily]], which shares the macro lineage but not the NHS components, and from [[ui-framework-from-base-ui-into-lily]], which covers React primitives. Use [[lily-design-system-nunjucks]] or [[lily-design-system-html]] for the target binding itself.
---

# UI Framework from NHS.UK frontend into Lily

Replace NHS.UK frontend components with Lily Design System components
while keeping what patients and staff can do on each page. NHS.UK
frontend renders HTML from Nunjucks macros with `nhsuk-` BEM classes,
ships its own Sass and JavaScript, and adds health-specific components
such as care cards, do and don't lists, contents lists, and review
dates. Lily's Nunjucks binding follows the same one-folder-per-macro
layout, so the two can collide on the search path during a staged move.

For an implementation request, change the templates and run the checks.
For a plan or review, use the same method to identify decisions and
missing evidence. Keep routing, clinical content, validation, and the
server framework stable unless changing them is in scope.

## Input required

- The templates, layouts, macro imports, Nunjucks environment setup,
  Sass entry point, and scripts that use `nhsuk-frontend`.
- The resolved `nhsuk-frontend` major version, the target Lily package
  and version, and the chosen theme.
- Whether the service is for patients or practitioners, and which UK
  nation's NHS identity it must follow.
- The clinical safety or content owner who approves changes to wording,
  urgency levels, and care advice.
- The supported browsers, assistive technologies, and content security policy.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions that change
the work, in one batch.

1. Which pages or journeys are in scope, and are any clinical advice pages?
2. Which Lily NHS theme fits: England, Scotland, or Wales, for patients or practitioners?
3. Do other services consume these templates, class names, or form field names?
4. Must NHS branding, the logo, and the Frutiger typeface stay, and who has confirmed the right to use them?
5. Who approves accessibility results and any wording change in care cards or warnings?

## Method

### 1. Find the real dependency boundary

Start with `package.json`, the lockfile, the Nunjucks configuration,
and the Sass entry point. Record the exact search paths, because the
macro import strings depend on them. Adapt these read-only searches.

```sh
rg -n 'nhsuk-frontend|dist/nhsuk|packages/components|template\.njk'
rg -n '\{% from "[a-z-]+/macro\.njk" import'
rg -n 'initAll|data-module="nhsuk-|nhsuk-frontend\.min\.js'
rg -n 'class="[^"]*nhsuk-|nhsuk-u-|nhsuk-grid-|nhsuk-width-container'
rg -n '@forward "nhsuk-frontend|@use "nhsuk-frontend|@import .*nhsuk|nhsuk-colour|\$color_nhsuk'
```

NHS.UK frontend 10 documents search paths such as
`node_modules/nhsuk-frontend/dist/nhsuk/components` and imports such as
`{% from "input/macro.njk" import input %}`. Older majors used a
`packages/` layout. Check which one the repository uses before writing
any search or path change. Find copied HTML too: services often paste
the rendered NHS markup instead of calling the macro.

### 2. Plan the Nunjucks search path for both systems

Lily's macros live at `components/<slug>/macro.njk` under the package
root. NHS.UK frontend 10 also has a `components/<name>/macro.njk` tree
under `dist/nhsuk`. If both roots are on the search path, Nunjucks
loads the first match, so `components/button/macro.njk` can resolve to
the NHS file. Put the Lily package root before the NHS roots while both
are installed, or import Lily through a distinct path, and test one
colliding macro explicitly.

Macro names collide too. NHS.UK frontend names are unprefixed, such as
`button`, `input`, `errorSummary`, and `card`, and several Lily
names match. Alias one side during the transition:

```njk
{% from "components/button/macro.njk" import button as lilyButton %}
```

Remove the aliases once the NHS imports are gone.

### 3. Capture a journey before replacing it

Pick one complete journey, such as a symptom checker step, a booking
form, or a health condition page. Record the page title, headings,
landmarks, each field's accessible name and description, error
summary behaviour, focus after submission, and submitted data. For a
content page, record the reading order, the care card urgency text,
and the review date.

NHS conventions to capture explicitly:

- Care card urgency is spoken through visually hidden text, such as
  "Urgent advice:", not only colour.
- Do and don't lists rely on the heading wording, not the icons.
- The first radio or checkbox ID equals `idPrefix`, and later items add
  a suffix. Error summary links depend on that.
- The NHS documentation marks the label `isPageHeading` option as
  deprecated in 10.6.1 in favour of a `heading` option. Check which
  form the source uses for labels and legends.

### 4. Map each NHS.UK component to Lily

Verify each slug in the Lily catalog and in the installed binding. The
Lily repository keeps an NHS mapping under `docs/migrating/`; its older
notes list textarea and character count as gaps, but the current
catalog has both.

- **Button** to `button`; a link styled as a button to a plain link or
  `action-link`. Secondary, reverse, and warning modifiers become theme
  or product CSS.
- **Text input, textarea, select, password input, and search** to
  `field` with `label`, `hint`, and `error-message`, around
  `text-input`, `text-area-input`, `select`, `password-input`, or
  `search-input`.
- **Character count** to `text-area-input-with-character-counter`.
- **Radios, checkboxes, date input, and fieldset** to `radio-group`,
  `checkbox-group`, `radio-input`, `checkbox-input`, `date-field`,
  and `fieldset`. Conditional reveal needs a local script.
- **Error summary and error message** to `error-summary` and `error-message`.
- **Card** to `card`; **care card** to `care-card` with
  `type: "non-urgent" | "urgent" | "immediate"` and `screenReaderPrefix`.
  Feature and clickable cards need `feature-card` or a heading link
  inside `card`, checked case by case.
- **Do and don't lists** to `do-list` and `dont-list` with their items.
- **Details and expander** to `details` or `expander`. NHS's expander
  is a styled `details`; Lily `expander` is a button with a region and
  needs `widget-init.js`. Prefer `details` to keep the native behaviour.
- **Inset text, warning callout, panel, and notification banner** to
  `inset-text`, `warning-callout`, `panel`, and `notification`.
- **Summary list, table, tabs, tag, and task list** to `summary-list`,
  `table`, `tab-bar` with `tab-panel`, `tag`, and `task-list`.
- **Action link, back link, breadcrumbs, contents list, pagination, and
  skip link** to `action-link`, `back-link`, `breadcrumb-nav`,
  `contents-nav`, `pagination-nav`, and `skip-link` with their families.
- **Review date** to `review-date`; **hero** to `hero`; **images** to
  `figure` or `image`.
- **Header and footer** to `header`, `navigation-menu`, `search-input`,
  and `footer`. Lily ships no NHS logo; the logo link is your markup.
- **NHS number fields** to `united-kingdom-national-health-service-number-input`
  or `england-national-health-service-number-input` from the separate
  `@lilydesignsystem/nunjucks-headless-identifiers` package. Check its
  validation against the service's rules before replacing a plain input.

### 5. Work through a radios question with an error

This NHS.UK source asks one question with radios.

```njk
{% from "radios/macro.njk" import radios %}

{{ radios({
  idPrefix: "contact", name: "contact",
  fieldset: { legend: { text: "How should we contact you?",
    classes: "nhsuk-fieldset__legend--l", isPageHeading: true } },
  hint: { text: "Select one option" },
  errorMessage: { text: errors.contact } if errors.contact else false,
  items: [{ value: "email", text: "Email" }, { value: "phone", text: "Phone" }]
}) }}
```

Here is the Lily Nunjucks version. Keep the IDs so the error summary
link `#contact` still reaches the first radio.

```njk
{% from "components/radio-group/macro.njk" import radioGroup %}
{% from "components/radio-input/macro.njk" import radioInput %}
{% from "components/label/macro.njk" import label as lilyLabel %}
{% from "components/hint/macro.njk" import hint as lilyHint %}
{% from "components/error-message/macro.njk" import errorMessage as lilyErrorMessage %}

{% call radioGroup({ labelledBy: "contact-legend", required: true,
  describedBy: "contact-hint contact-error" if errors.contact else "contact-hint" }) %}
  <legend id="contact-legend"><h1>How should we contact you?</h1></legend>
  {{ lilyHint({ id: "contact-hint", text: "Select one option" }) }}
  {% if errors.contact %}
    {{ lilyErrorMessage({ id: "contact-error", visuallyHiddenText: "Error: ",
      text: errors.contact }) }}
  {% endif %}
  {% for item in [{ value: "email", text: "Email" }, { value: "phone", text: "Phone" }] %}
    {% set itemId = "contact" if loop.first else "contact-" + loop.index %}
    {{ radioInput({ id: itemId, name: "contact", value: item.value,
      checked: values.contact == item.value }) }}
    {{ lilyLabel({ for: itemId, text: item.text }) }}
  {% endfor %}
{% endcall %}
```

Lily `radio-group` renders a `fieldset` with `role="radiogroup"` and
no legend of its own, so the legend is written inside it and named with
`labelledBy`. Lily `error-message` has `role="alert"`; test whether it
announces alongside the error summary and agree the intended result.

### 6. Replace NHS.UK JavaScript

List every component that `initAll` or `data-module` initialises in
rendered pages. NHS.UK frontend scripts cover behaviours such as the
header menu, character count, error summary focus, tabs, and button
double-click prevention; confirm the list for the installed version.

- Native in Lily: `details`, radios, checkboxes, and skip links.
- Lily scripts: `components/widget-init.js` `autoInit()` for the
  character counter, expander, and dialogs, and `tab-bar.js` for tabs.
- Local adapters: error summary focus on load, conditional reveal,
  header menu collapsing at narrow widths, and double-submit protection.
  Guard double submission on the server too.

### 7. Transfer styling

Start from a Lily NHS theme in `themes/`, such as
`united-kingdom-national-health-service-england-for-patients.css` or the
practitioner, Scotland, and Wales variants. These are independent
implementations against Lily class hooks, not NHS stylesheets.

- Replace `nhsuk-u-` spacing, width, and typography utilities with
  product CSS. Lily has no utilities.
- Replace `nhsuk-width-container`, `nhsuk-main-wrapper`, and
  `nhsuk-grid-` classes with product layout on semantic elements, or
  with `grail-layout` when the page shape fits.
- Replace Sass colour variables or functions and spacing mixins with
  the theme's CSS custom properties.
- Replace `nhsuk-u-visually-hidden` with `screen-reader-span`.
- Map size modifiers such as `nhsuk-label--l` and
  `nhsuk-fieldset__legend--l` to product CSS on the heading.

The NHS identity, logo, and typeface have their own usage and licensing
terms. Confirm them before copying assets. Test 400% zoom, a 320 CSS
pixel viewport, forced colours, and printing of care advice.

### 8. Verify and retire NHS.UK frontend

Run template tests, browser tests, and the regression journey after each
slice. Compare titles, urgency announcements, focus, and payloads. Have
the content owner review any changed clinical wording.

Search again for NHS macro imports, `nhsuk-` classes, `initAll`, Sass
imports, copied assets, and the template extending `template.njk`.
Remove the NHS search paths, then `nhsuk-frontend` from the manifest,
only when every page renders without them.

## Output format

For an implementation, deliver the change and summarise the verification.
For a plan, order slices by journey and clinical risk. For a review,
report the highest-impact gaps first. Use one entry per component.

```text
NHS.UK macro or class / pages using it
Source behaviour and evidence (urgency text, focus, payload)
Lily slug and package, native element, or local adapter
Search path, alias, ID wiring, and script
Before and after checks, including error and keyboard paths
Intentional differences, unresolved gaps, content sign-off, and rollback
```

## Ground rules

- Never change clinical advice, urgency levels, or review dates as a side effect.
- Keep field names, IDs used in error links, and submitted values stable.
- Keep all visible and visually hidden text in application content.
- Do not keep NHS branding without confirming the right to use it.
- Report untested assistive technologies and browsers explicitly.

## Self-check before answering

- Does every Lily import resolve to the Lily file, not an NHS file?
- Does each care card announce its urgency in words?
- Do error links reach their fields, and do payloads match?
- Is each former script behaviour covered, adapted, or listed as a gap?
- Which `nhsuk-` classes, assets, and search paths remain, and why?

## Common pitfalls

- A Lily import silently resolving to an NHS macro on a shared search path.
- Shadowed macro names after importing both `button` macros into one template.
- Losing the "Urgent advice:" hidden prefix when restyling a care card.
- Replacing a native `details` expander with a script-dependent one.
- Leaving `nhsuk-u-` utilities that no stylesheet defines.
- Treating a matching screenshot as proof of screen reader parity.

## Example prompt

> Move our NHS.UK frontend health condition pages and the appointment
> request form to Lily Nunjucks macros with the England patient theme.
> Keep the care card wording, the review date, and the form payload.
> Show that the NHS imports and Lily imports do not collide while both
> are installed.

## Learn more

- [NHS digital service manual design system](https://service-manual.nhs.uk/design-system) documents the source components and macro options.
- [NHS.UK frontend on GitHub](https://github.com/nhsuk/nhsuk-frontend) covers installation, Nunjucks configuration, Sass, and JavaScript.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog. Check it against the installed package.
- [[lily-design-system-nunjucks]] and [[lily-design-system-html]] cover the target bindings, and [[nunjucks-programming]] covers the template language.
- [[ui-framework-from-govuk-frontend-into-lily]] covers the related GOV.UK system.
- [[accessibility-testing]], [[screen-reader-testing]], and [[web-content-accessibility-guidelines]] cover complementary checks.
