---
name: ui-framework-from-govuk-frontend-into-lily
description: Use when replacing GOV.UK Frontend (govuk-frontend Nunjucks macros, govuk- BEM classes, data-module scripts, and Sass settings) with Lily Design System, or reviewing such a conversion for form behaviour, error handling, and accessibility. Distinct from [[ui-framework-from-nhsuk-frontend-into-lily]] and [[ui-framework-from-ons-design-system-into-lily]], which cover related UK systems, and from [[ui-framework-from-base-ui-into-lily]], which covers React primitives. Use [[lily-design-system-nunjucks]] or [[lily-design-system-html]] for the target binding itself.
---

# UI Framework from GOV.UK Frontend into Lily

Replace GOV.UK Frontend components with Lily Design System components
while keeping what people can do in each transaction. GOV.UK Frontend
is a server-rendered system: Nunjucks macros take one parameter object,
compute IDs and `aria-describedby` lists, and emit `govuk-` BEM markup.
A bundle then initialises every element with a `data-module` attribute.
Lily's Nunjucks binding is headless: each macro emits one semantic
element with a kebab-case class, and the template author wires labels,
hints, errors, and scripts.

For an implementation request, change the templates and run the checks.
For a plan or review, use the same method to identify decisions and
missing evidence. Keep routing, session handling, validation, and the
server framework stable unless changing them is in scope.

## Input required

- The templates, layouts, macros, filters, Sass entry points, and scripts
  that use `govuk-frontend`, plus any prototype-kit or local wrappers.
- The resolved `govuk-frontend` version, the target Lily package and
  version, and the chosen theme.
- Whether the service runs on a GOV.UK domain and must keep GOV.UK
  branding, and who decides that.
- The supported browsers, assistive technologies, languages, and the
  production content security policy.
- The journeys in scope and the behaviour that must survive.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions that change
the work, in one batch.

1. Which journeys or page templates are in scope, and in what order?
2. Must the result keep GOV.UK appearance through a Lily theme, or move to a different identity?
3. Do other teams consume these templates, macros, class names, or form field names?
4. Which GOV.UK behaviours depend on JavaScript today, and must each still work without it?
5. Which differences are intentional, and who signs off the accessibility checks?

## Method

### 1. Find the real dependency boundary

Start with `package.json`, the lockfile, the Nunjucks environment setup,
and the Sass entry point. Find every macro import, every hand-written
`govuk-` class, and every place JavaScript is initialised. Adapt these
read-only searches to the source tree.

```sh
rg -n 'govuk-frontend|govuk/components/|govuk/template|govuk-prototype-kit'
rg -n 'import govuk[A-Z][A-Za-z]+|govuk[A-Z][A-Za-z]+\(\{'
rg -n 'data-module="govuk-|initAll|createAll|govuk-frontend-supported|js-enabled'
rg -n 'class="[^"]*govuk-|govuk-!-|govuk-visually-hidden|govuk-grid-'
rg -n '@use "govuk-frontend|@import .*govuk|\$govuk-|govuk-colour\(|govuk-spacing\('
```

Treat matches as leads. A template may copy GOV.UK HTML without the
macro, so search classes as well as imports. Record the template that
extends `govuk/template.njk`, its blocks, and any custom filters that
build `errorList`, `items`, or `rows` arrays from validation results.

### 2. Capture a journey before replacing it

Pick one complete transaction: a question page, its error state, the
check answers page, and the confirmation. Submit it empty, then with
one invalid field, then correctly. Record the page title, the error
summary, where focus lands, each field's accessible name and
description, the submitted form data, and the redirect.

GOV.UK conventions to capture explicitly:

- The page title gains an "Error: " prefix when validation fails.
- The error summary script moves focus to the summary on load. Clicking
  a summary link focuses the field and scrolls its label or legend into view.
- An input in error has `aria-describedby` listing the hint ID and the
  error ID, and the error text starts with visually hidden "Error:".
- Conditionally revealed questions inside radios or checkboxes, and
  whether their fields are submitted when hidden.
- Back links, "Change" links in summary lists, and their hidden context.

Write a regression test at the user boundary. Query by role and name,
compare `FormData` or the request body, and keep the test running
against both implementations.

### 3. Map each GOV.UK component to Lily

Verify each slug in the Lily catalog and in the installed binding. The
Lily repository also keeps a GOV.UK mapping in
`docs/migrating/govuk.md`; use it as a starting point and confirm each
row against the installed version.

- **Button** to `button`. A GOV.UK button with `href` renders a link
  with `role="button"`. Use a plain link, `action-link`, or a Lily
  `button` according to whether it navigates or acts. Start buttons
  are links.
- **Text input, textarea, and password input** to `field` with
  `label`, `hint`, `text-input` or `text-area-input`, and
  `error-message`. Use `password-input-or-text-input-div` for the
  show-and-hide toggle.
- **Character count** to `text-area-input-with-character-counter`,
  whose counter wording comes from `counterTemplate`.
- **Radios and checkboxes** to `fieldset`, `radio-group` or
  `checkbox-group`, `radio-input` or `checkbox-input`, and `label`.
  Conditional reveal has no Lily equivalent; keep a small local script
  or split the question across pages.
- **Date input** to `date-field`, which takes `dayLabel`, `monthLabel`,
  `yearLabel`, and `order: "dmy"`. Check that the submitted part names
  match what the server reads.
- **Select, file upload, and fieldset** to `select`, `file-input` or
  `file-upload`, and `fieldset`.
- **Error summary and error message** to `error-summary` and
  `error-message`.
- **Summary list, table, tag, and task list** to `summary-list` with
  `summary-list-item`, `table` and its family, `tag`, and
  `task-list` with `task-list-item`.
- **Details, accordion, and tabs** to `details`, `accordion-list`
  with `accordion-list-item`, and `tab-bar`, `tab-bar-button`, and
  `tab-panel`. Lily's accordion item is a native `details`; it has
  no "Show all sections" control.
- **Inset text, warning text, panel, and notification banner** to
  `inset-text`, `warning-text`, `panel`, and `notification`
  (`variant: "success"` for a success banner).
- **Header, service navigation, footer, phase banner, skip link, back
  link, breadcrumbs, and pagination** to `header`, `navigation-menu`,
  `footer`, `phase-banner`, `skip-link`, `back-link`,
  `breadcrumb-nav`, and `pagination-nav` with their families.
- **Exit this page** to `quick-exit-link`, which also supports pressing
  Shift three times. Compare the destination, history handling, and
  the loading overlay GOV.UK shows.
- **Cookie banner** to `cookie-banner`, whose accept and reject buttons
  have equal weight. It stores nothing and sets no cookie, so consent
  storage and script loading stay in your code.
- **Feedback** to `page-feedback`. It sends nothing, so recording the
  answer and any follow-up form stay in your code.

Lily ships no crown, logo, or typeface. Header and footer branding is
your markup and CSS.

### 4. Translate macro parameters into explicit wiring

A GOV.UK macro call is one object; the Lily equivalent is several calls
that you connect by ID. Translate deliberately:

- `label.isPageHeading` and `fieldset.legend.isPageHeading` map to
  `isPageHeading` on Lily `label` and `fieldset`.
- `hint.text` and `errorMessage.text` become separate `hint` and
  `error-message` calls with IDs. Build `describedBy` yourself, in
  the same order GOV.UK used: hint, then error.
- `formGroup.classes` and the error modifier become Lily `field`, whose
  `error` parameter sets `data-state="invalid"` for styling.
- `items` arrays become loops over radio or checkbox pairs. Keep
  `idPrefix` naming so links from the error summary still resolve.
- `classes` such as `govuk-input--width-10` become theme or product
  CSS on the Lily class hook.

GOV.UK macros escape `text` and pass `html` through. Lily macros
follow the same `text` and `html` convention. Keep untrusted values
in `text`.

### 5. Work through a question page with an error

This GOV.UK source asks one question and shows a validation error.

```njk
{% from "govuk/components/error-summary/macro.njk" import govukErrorSummary %}
{% from "govuk/components/input/macro.njk" import govukInput %}

{% if errors.fullName %}
  {{ govukErrorSummary({ titleText: "There is a problem",
    errorList: [{ text: errors.fullName, href: "#full-name" }] }) }}
{% endif %}

{{ govukInput({
  id: "full-name", name: "fullName", autocomplete: "name", spellcheck: false,
  label: { text: "What is your full name?", classes: "govuk-label--l", isPageHeading: true },
  hint: { text: "As shown on your passport" },
  errorMessage: { text: errors.fullName } if errors.fullName else false
}) }}
```

Here is the Lily Nunjucks version. The macros come from
`@lilydesignsystem/nunjucks-headless` with the package root on the
Nunjucks search path.

```njk
{% from "components/error-summary/macro.njk" import errorSummary %}
{% from "components/field/macro.njk" import field %}
{% from "components/label/macro.njk" import label %}
{% from "components/hint/macro.njk" import hint %}
{% from "components/error-message/macro.njk" import errorMessage %}
{% from "components/text-input/macro.njk" import textInput %}

{% if errors.fullName %}
  {{ errorSummary({ title: "There is a problem",
    errors: [{ text: errors.fullName, href: "#full-name" }] }) }}
{% endif %}

{% call field({ error: errors.fullName }) %}
  {{ label({ for: "full-name", text: "What is your full name?", isPageHeading: true }) }}
  {{ hint({ id: "full-name-hint", text: "As shown on your passport" }) }}
  {% if errors.fullName %}
    {{ errorMessage({ id: "full-name-error", visuallyHiddenText: "Error: ",
      text: errors.fullName }) }}
  {% endif %}
  {{ textInput({ id: "full-name", name: "fullName", autocomplete: "name",
    spellcheck: false, invalid: errors.fullName,
    describedBy: "full-name-hint full-name-error" if errors.fullName else "full-name-hint",
    errormessage: "full-name-error" if errors.fullName else "" }) }}
{% endcall %}
```

Check three differences before accepting this. Lily `error-message`
renders `role="alert"` and `error-summary` does too, so a failed
submission can announce twice; test with a screen reader and decide.
Lily `error-summary` has `tabindex="-1"` but does not focus itself, so
add a small script that focuses it on load. A plain summary link jumps
to the input; verify where focus lands and whether the label scrolls
into view, as GOV.UK's script ensures.

### 6. Replace data-module behaviour

List every `data-module` value in rendered pages, not only in source.
For each, decide whether Lily markup covers it natively, a Lily script
covers it, or a local adapter is needed.

- Native: details, accordion items, radios, checkboxes, and skip links.
- Lily scripts: `components/widget-init.js` (`autoInit()`) for the
  character counter, expander, and modal dialogs, plus per-component
  modules such as `tab-bar.js` and `quick-exit-link.js`. Check each
  module's `autoInit` export in the installed version.
- Local adapters: conditional reveal, "Show all sections", and the
  button's double-click prevention (`preventDoubleClick`). Guard
  double submission on the server too.

Remove the inline script that adds `js-enabled` and
`govuk-frontend-supported` to the body only after no CSS or script
depends on those classes. Check the content security policy hash or
nonce that allowed it.

### 7. Transfer styling

Start from `themes/united-kingdom-government-digital-service.css`,
which is an independent Lily theme tracking GOV.UK Frontend's palette.
It styles Lily class hooks, not `govuk-` classes. Replace in order:

- Sass settings such as `$govuk-assets-path` and `$govuk-font-family`,
  and functions such as `govuk-colour()` and `govuk-spacing()`, with
  the theme's CSS custom properties.
- Override classes (`govuk-!-margin-bottom-4`, `govuk-!-width-one-half`)
  with product CSS. Lily has no spacing or width utilities.
- Typography classes (`govuk-heading-l`, `govuk-body`, `govuk-caption-m`)
  and grid classes (`govuk-grid-row`, `govuk-grid-column-two-thirds`)
  with product CSS on semantic elements.
- `govuk-visually-hidden` with `screen-reader-span`, which the themes hide.
- Button modifiers (`--secondary`, `--warning`, `--start`) with
  scoped classes or data attributes that the theme or product CSS styles.

GOV.UK guidance restricts the crown, GOV.UK logotype, and GDS Transport
typeface to services on GOV.UK. Confirm whether the converted service
may keep them before copying assets. Test 200% and 400% zoom, forced
colours, a 320 CSS pixel viewport, and printed pages.

### 8. Verify and retire GOV.UK Frontend

Run template tests, browser tests, and the regression journey after each
slice. Compare titles, focus order, announcements, and submitted data.
Test with JavaScript disabled where GOV.UK worked without it.

Search again for macro imports, `govuk-` classes, `data-module`, Sass
imports, copied assets (fonts, images, manifest, favicon), and the
template that extends `govuk/template.njk`. Remove `govuk-frontend`
from the manifest with the existing package manager only when the
production bundle and every template are free of it.

## Output format

For an implementation, deliver the change and summarise the verification.
For a plan, order slices by journey and risk. For a review, report the
highest-impact gaps first. Use one entry per component or pattern.

```text
GOV.UK macro, class, or data-module / pages using it
Source behaviour and evidence (title, focus, announcement, payload)
Lily slug and binding, native element, or local adapter
ID and describedBy wiring, script, and no-JavaScript behaviour
Before and after checks, including the error path and keyboard path
Intentional differences, unresolved gaps, and rollback
```

## Ground rules

- Keep field names, IDs used in error links, and submitted values stable.
- Keep all visible text, including "Error:" prefixes, in application content.
- Use macros and parameters verified in the installed Lily version.
- Do not keep GOV.UK branding without permission to use it.
- Report untested assistive technologies and browsers explicitly.

## Self-check before answering

- Does each error link reach and focus its field?
- Does every input list its hint and error in `aria-describedby`?
- Do both builds submit the same names and values, including date parts?
- Is each former `data-module` behaviour covered, adapted, or listed as a gap?
- Does the page work at 400% zoom and without JavaScript where it did before?
- Which `govuk-` classes, assets, and scripts remain, and why?

## Common pitfalls

- Swapping macro names while losing the IDs GOV.UK computed.
- Leaving `govuk-!-` overrides or grid classes that no stylesheet defines.
- Announcing the same error twice through two `role="alert"` regions.
- Forgetting the error summary focus and the "Error: " title prefix.
- Dropping conditional reveal and submitting hidden fields unexpectedly.
- Treating a matching screenshot as proof of screen reader parity.

## Example prompt

> Convert our "Apply for a licence" question pages from GOV.UK Frontend
> macros to Lily Nunjucks macros. Keep the field names and the check
> answers page. Show that the error summary still takes focus, each
> error links to its field, and date of birth submits the same parts.
> List any GOV.UK behaviour that needs a local script.

## Learn more

- [GOV.UK Design System](https://design-system.service.gov.uk/) documents the source components, patterns, and macro options.
- [GOV.UK Frontend documentation](https://frontend.design-system.service.gov.uk/) covers installation, Sass settings, and JavaScript initialisation.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog. Check it against the installed package.
- [[lily-design-system-nunjucks]] and [[lily-design-system-html]] cover the target bindings, and [[nunjucks-programming]] covers the template language.
- [[ui-framework-from-nhsuk-frontend-into-lily]] and [[ui-framework-from-ons-design-system-into-lily]] cover related UK systems.
- [[accessibility-testing]], [[screen-reader-testing]], and [[web-content-accessibility-guidelines]] cover complementary checks.
