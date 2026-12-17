---
name: ui-framework-from-ons-design-system-into-lily
description: Use when replacing the ONS Design System (@ons/design-system ons-prefixed Nunjucks macros, ons- classes, CDN-loaded CSS and JavaScript, and survey patterns such as mutually exclusive answers) with Lily Design System, or reviewing such a conversion for survey data, validation, and accessibility. Distinct from [[ui-framework-from-govuk-frontend-into-lily]] and [[ui-framework-from-nhsuk-frontend-into-lily]], which cover other UK systems with different macro conventions, and from [[ui-framework-from-base-ui-into-lily]]. Use [[lily-design-system-nunjucks]] or [[lily-design-system-html]] for the target binding itself.
---

# UI Framework from ONS Design System into Lily

Replace Office for National Statistics Design System components with
Lily Design System components while keeping what respondents and
readers can do. The ONS system renders HTML from Nunjucks macros named
`onsInput`, `onsRadios`, `onsPanel`, and so on, each in a
`components/<name>/_macro.njk` file. Its CSS and JavaScript are usually
loaded from the ONS CDN. It carries survey patterns that most systems
lack: mutually exclusive answers, "other" options that reveal a field,
address lookup, timeout warnings, and household relationships.

For an implementation request, change the templates and run the checks.
For a plan or review, use the same method to identify decisions and
missing evidence. Keep survey routing, question wording, validation,
and the data model stable unless changing them is in scope.

## Input required

- The templates, layouts, macro imports, Nunjucks environment setup,
  CDN references, and any local Sass or scripts.
- The `@ons/design-system` version in use, or the CDN version pinned
  in the layout, and the target Lily package and version.
- The survey or publication owner who approves wording, and the data
  contract for each answer (field names, values, and codes).
- The supported browsers, assistive technologies, languages (often
  English and Welsh), and the production content security policy.
- The questionnaire sections or pages in scope.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions that change
the work, in one batch.

1. Which pages, questionnaire sections, or publication templates are in scope?
2. Must the ONS appearance stay, and who will build or approve a Lily theme for it?
3. Which downstream systems consume field names, values, or codes from these forms?
4. Which ONS scripts must keep working without a page reload, such as address lookup or the timeout warning?
5. Who signs off accessibility and Welsh-language results?

## Method

### 1. Find the real dependency boundary

Start with `package.json`, the lockfile, the Nunjucks configuration,
and the base layout. Record how CSS and JavaScript arrive: CDN tags,
a pinned version, and any `csp_nonce` helper. Adapt these read-only searches.

```sh
rg -n '@ons/design-system|cdn\.ons\.gov\.uk|layout/_template\.njk'
rg -n '_macro\.njk" import ons[A-Z]|ons[A-Z][A-Za-z]+\(\{'
rg -n 'class="[^"]*ons-|ons-u-|ons-grid|ons-container|ons-js-'
rg -n 'mutuallyExclusive|charCheckLimit|"other":|autosuggest|onsTimeoutModal|csp_nonce'
```

ONS macro names carry the `ons` prefix and live in `_macro.njk` files,
so they do not collide with Lily's `macro.njk` files or unprefixed
names. Both can stay on the search path during a staged move. Still
confirm which file each import resolves to.

### 2. Capture a question page before replacing it

Pick one complete questionnaire path, including a validation failure,
a routing branch, and the summary page. Record the page title, the
question heading, each field's accessible name and description, the
error panel and where focus goes, the submitted fields, and the next
page chosen.

ONS conventions to capture explicitly:

- An error summary is `onsPanel` with `variant: "error"`, a title, and an
  ordered list of in-page links. An inline error wraps the field in an
  error panel through `onsField` and `onsError`.
- `onsInput` with `type: "number"` renders a text input with
  `pattern="[0-9]*"` and `inputmode="numeric"`, on purpose, so browsers
  do not discard non-numeric input before the server sees it.
- `label.description` renders hint text whose ID is
  `<label.id>-description-hint`, or `description-hint` when no label ID
  is given, which can repeat on a page.
- Mutually exclusive answers clear the other answers when chosen, and
  announce that change.
- Radios and checkboxes can reveal an "other" field when selected.

Write a regression test at the user boundary. Query by role and name,
compare the request body, and keep it running against both versions.

### 3. Map each ONS component to Lily

Verify each slug in the Lily catalog and the installed binding.

- **Input, textarea, select, and password** to `field` with `label`,
  `hint`, and `error-message`, around `text-input`, `email-input`,
  `tel-input`, `text-area-input`, `select`, or
  `password-input-or-text-input-div`.
- **Character check limit** to `text-area-input-with-character-counter`
  for text areas. For a single-line input, keep a local counter.
- **Radios, checkboxes, and fieldset** to `radio-group`,
  `checkbox-group`, `radio-input`, `checkbox-input`, and `fieldset`.
  "Other" reveals need a local script.
- **Mutually exclusive** has no Lily catalog component. Keep it as a
  local adapter around native checkboxes, with its own live
  announcement, and test it with a screen reader.
- **Date input and duration** to `date-field`, and to a `fieldset` of
  numeric text inputs for durations.
- **Autosuggest and address input** to `autosuggest` and `address-input`.
  Lily supplies markup and keyboard behaviour; the lookup service,
  filtering, and manual entry fallback stay yours.
- **Panel** by variant: info to `information-callout` or `notification`,
  warn to `warning-callout` or `warning-text`, success to
  `success-panel`, error to `error-summary`, and announcement to
  `announcement-banner`.
- **Timeout modal and timeout panel** to `timeout-dialog`. Lily ships the
  dialog markup; the countdown, session extension request, and
  sign-out stay yours.
- **Modal, details, details panel, and accordion** to `dialog`,
  `details`, and `accordion-list` with `accordion-list-item`.
- **Summary, table, tabs, and status** to `summary-list`, `table` or
  `data-table`, `tab-bar` with `tab-panel`, and `status-tag`.
- **Header, navigation, footer, breadcrumbs, pagination, section
  navigation, table of contents, skip to content, and back to top** to
  `header`, `navigation-menu`, `footer`, `breadcrumb-nav`,
  `pagination-nav`, `section-nav`, `contents-nav`, `skip-link`, and
  `go-to-top`.
- **Phase banner, cookies banner, and browser banner** to `phase-banner`,
  `announcement-banner`, and `banner`. Consent storage stays yours.
- **Card, featured article, hero, document list, related content, share
  page, timeline, quote, figure, image, and video** to `card`,
  `feature-card`, `hero`, `document-list`, `related-content`,
  `share-page`, `timeline-list`, `blockquote`, `figure`, `image`, and
  `video-player`.
- **Upload, language selector, and feedback** to `file-input`, the Lily
  locale picker helper for the binding, and `page-feedback`.
- **Chart** to the Lily chart components, such as `bar-chart`,
  `column-chart`, and `line-chart`. Compare data tables and
  descriptions offered as chart alternatives.
- **Relationships, access code, and messages** need case-by-case review;
  compose them from `fieldset`, radios, `text-input`, and lists, or
  keep local adapters.

### 4. Work through a numeric question with an error

This ONS source asks a numeric question and shows an error summary.

```njk
{% from "components/panel/_macro.njk" import onsPanel %}
{% from "components/list/_macro.njk" import onsList %}
{% from "components/input/_macro.njk" import onsInput %}

{% if errors.staff %}
  {% call onsPanel({ "title": "There is a problem with your answer", "variant": "error" }) %}
    {{ onsList({ "element": "ol", "itemsList": [
      { "text": errors.staff, "url": "#staff", "variants": "inPageLink" }] }) }}
  {% endcall %}
{% endif %}

{{ onsInput({
  "id": "staff", "name": "staff", "type": "number", "width": "4",
  "label": { "id": "staff-label", "text": "How many people work here?",
    "description": "Include part-time staff" },
  "error": { "id": "staff-error", "text": errors.staff } if errors.staff else false
}) }}
```

Here is the Lily Nunjucks version. It keeps the text input with a
numeric pattern rather than switching to a `type="number"` control.

```njk
{% from "components/error-summary/macro.njk" import errorSummary %}
{% from "components/field/macro.njk" import field %}
{% from "components/label/macro.njk" import label %}
{% from "components/hint/macro.njk" import hint %}
{% from "components/error-message/macro.njk" import errorMessage %}
{% from "components/text-input/macro.njk" import textInput %}

{% if errors.staff %}
  {{ errorSummary({ title: "There is a problem with your answer",
    errors: [{ text: errors.staff, href: "#staff" }] }) }}
{% endif %}

{% call field({ error: errors.staff }) %}
  {{ label({ for: "staff", text: "How many people work here?" }) }}
  {{ hint({ id: "staff-label-description-hint", text: "Include part-time staff" }) }}
  {% if errors.staff %}
    {{ errorMessage({ id: "staff-error", visuallyHiddenText: "Error: ", text: errors.staff }) }}
  {% endif %}
  {{ textInput({ id: "staff", name: "staff", inputmode: "numeric", pattern: "[0-9]*",
    maxlength: 4, invalid: errors.staff,
    describedBy: "staff-label-description-hint staff-error" if errors.staff
      else "staff-label-description-hint",
    errormessage: "staff-error" if errors.staff else "" }) }}
{% endcall %}
```

Check the differences before accepting this. Lily `error-summary`
renders an unordered list, not the ONS ordered list. It has
`tabindex="-1"` but does not focus itself, so add a script if the ONS
page moved focus to the panel. The ONS `width` option set only the
visual width; `maxlength` here is a new constraint, so drop it unless
the owner wants it. Lily `error-message` has `role="alert"`; test how
it announces alongside the summary.

### 5. Replace ONS JavaScript

List each behaviour the ONS bundle adds on the rendered pages:
mutually exclusive clearing, "other" reveals, character checks,
autosuggest and address lookup, the timeout modal, tabs, table sorting,
and the header menu. Note any `listeners` option, which writes inline
scripts that need the CSP nonce.

- Native in Lily: `details`, radios, checkboxes, and `select`.
- Lily scripts: `components/widget-init.js` `autoInit()` for the
  character counter and dialogs, and per-component modules such as
  `autosuggest.js` and `tab-bar.js`. Check each export in the installed version.
- Local adapters: mutually exclusive answers, "other" reveals, the
  timeout countdown and session extension, and address lookup requests.

Replace inline listeners with external scripts where possible so the
content security policy can drop per-page nonces.

### 6. Transfer styling

Lily has no ONS reference theme. Start from a neutral theme in
`themes/` and add a brand overlay, or write a theme, using the Lily
class hooks and CSS custom properties.

- Replace `ons-u-` utilities (spacing such as `ons-u-mb-no`, type size
  such as `ons-u-fs-s`, and visually hidden helpers) with product CSS
  and `screen-reader-span`.
- Replace `ons-container` and `ons-grid` layout with product CSS or
  `grail-layout`.
- Map modifiers such as `ons-input--w-4`, `ons-panel--info`, and button
  variants to theme rules on Lily class hooks or data attributes.
- Remove the CDN stylesheet only when no page uses `ons-` classes.

The ONS brand belongs to the Office for National Statistics. Confirm the
right to reproduce it before copying colours, logos, or fonts. Test
400% zoom, a 320 CSS pixel viewport, forced colours, and Welsh text length.

### 7. Verify and retire the ONS Design System

Run template tests, browser tests, and the regression path after each
slice. Compare titles, focus, announcements, routing, and submitted
data, including codes and empty answers. Have the survey owner confirm
wording.

Search again for `ons` macro imports, `ons-` classes, CDN tags,
`_template.njk` layouts, and inline listeners. Remove
`@ons/design-system` and the CDN references only when every page
renders and submits without them.

## Output format

For an implementation, deliver the change and summarise the verification.
For a plan, order slices by questionnaire section and data risk. For a
review, report the highest-impact gaps first. Use one entry per component.

```text
ONS macro, class, or script / pages using it
Source behaviour and evidence (focus, announcement, payload, routing)
Lily slug and binding, native element, or local adapter
ID wiring, scripts, and CSP changes
Before and after checks, including error, keyboard, and Welsh paths
Intentional differences, unresolved gaps, owner sign-off, and rollback
```

## Ground rules

- Keep field names, values, codes, and routing identical unless the data owner agrees.
- Keep question wording and visible or hidden text in application content.
- Use macros and parameters verified in the installed Lily version.
- Do not reproduce the ONS brand without confirming the right to use it.
- Report untested assistive technologies, browsers, and languages explicitly.

## Self-check before answering

- Do both versions submit the same fields, values, and codes, including empty answers?
- Does each error link reach its field, and is focus handled as before?
- Do mutually exclusive answers still clear and announce correctly?
- Do numeric fields still accept and return what the server validates?
- Which ONS classes, CDN references, and scripts remain, and why?

## Common pitfalls

- Switching numeric answers to `type="number"` and losing invalid input.
- Dropping mutually exclusive behaviour because Lily has no component for it.
- Reusing the default `description-hint` ID for several fields.
- Leaving the timeout dialog without the countdown and session logic.
- Leaving `ons-u-` utilities that no stylesheet defines.
- Treating a matching screenshot as proof of screen reader parity.

## Example prompt

> Convert the "About your business" section of our ONS survey from ONS
> Design System macros to Lily Nunjucks macros. Keep field names, codes,
> and routing. Show that numeric answers still accept what the server
> validates, errors link to fields, and the "None of these" option still
> clears the other checkboxes.

## Learn more

- [ONS Design System](https://service-manual.ons.gov.uk/design-system) documents the source components and patterns.
- [ONS Design System on GitHub](https://github.com/ONSdigital/design-system) holds the macro source and examples.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog. Check it against the installed package.
- [[lily-design-system-nunjucks]] and [[lily-design-system-html]] cover the target bindings, and [[nunjucks-programming]] covers the template language.
- [[ui-framework-from-govuk-frontend-into-lily]] and [[ui-framework-from-nhsuk-frontend-into-lily]] cover related UK systems.
- [[accessibility-testing]], [[screen-reader-testing]], and [[web-content-accessibility-guidelines]] cover complementary checks.
