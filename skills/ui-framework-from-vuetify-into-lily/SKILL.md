---
name: ui-framework-from-vuetify-into-lily
description: Use when replacing Vuetify components (v-btn, v-text-field, v-dialog, v-data-table, and other v- components configured by createVuetify) with Lily Design System Vue components, or reviewing a partial conversion for behavior, accessibility, form validation, and styling parity. Differs from [[ui-framework-from-material-ui-into-lily]] and [[ui-framework-from-angular-material-into-lily]], which cover other Material Design libraries, because Vuetify adds a layout system, global defaults, utility classes, and its own validation rules. Use [[lily-design-system-vue]] for the target binding and [[vue-programming]] for general Vue work.
---

# UI Framework from Vuetify into Lily

Replace Vuetify components with the smallest Lily Design System composition
that preserves what people can do. Vuetify is a styled Material Design
library for Vue. An app usually installs it once with `createVuetify()`,
which sets themes, icon sets, global component defaults, and locale, and
wraps the page in `v-app` so the layout system can size `v-app-bar`,
`v-navigation-drawer`, and `v-main`. Lily's Vue binding,
`@lilydesignsystem/vue-headless`, ships unstyled Vue 3 components with
`v-model` support and no CSS, utilities, or layout system.

For an implementation request, change the code and run the checks. For a
plan or review, use the same method to find decisions and missing evidence.
Keep routing, stores, and the Vue and Nuxt versions stable unless changing
them is in scope.

## Input required

- The Vuetify version (2 and 3 differ in API), the `createVuetify()`
  configuration, and any `vite-plugin-vuetify` or Nuxt module settings.
- The components, local wrappers, consumers, Sass settings, and tests in scope.
- The icon set (`@mdi/font`, `@mdi/js`, or another) and where icons appear.
- The installed Lily Vue binding and the target theme.
- Supported browsers, input methods, languages, and rendering modes.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions that change the
work, in one batch.

1. Which views or journeys are in scope, and does the `v-app` layout move too?
2. Should the Material look stay, or is a Lily theme part of the change?
3. Which forms rely on `v-form` validation, `validate()`, or `reset()`?
4. Which global defaults set in `createVuetify()` change behavior, not just looks?
5. Which differences are acceptable, and how will we verify them?

## Method

### 1. Find the real Vuetify boundary

Start with `package.json`, the lockfile, the plugin file that calls
`createVuetify()`, and Vite or Nuxt configuration. Vuetify reaches a
codebase through auto-imported components, composables, utility classes,
theme CSS variables, and icon names. Adapt these read-only searches.

```sh
rg -n "createVuetify|vite-plugin-vuetify|vuetify-nuxt-module|from ['\"]vuetify"
rg -n '<v-[a-z-]+|<V[A-Z][A-Za-z]+' --glob '*.vue'
rg -n 'useTheme|useDisplay|useLocale|useGoTo|useDate' --glob '*.{vue,ts,js}'
rg -n ':rules=|validate-on|error-messages|\.validate\(\)|\.resetValidation\(\)|#activator'
rg -n 'class="[^"]*\b(m[atblrxy]?|p[atblrxy]?)-[0-9]|\b(d-flex|text-h[1-6]|bg-[a-z]+|elevation-[0-9]+)|--v-theme-|mdi-[a-z-]+'
```

Treat matches as leads. Auto-import means components appear without import
statements, so search templates, not only scripts. Record every `defaults`
entry in `createVuetify()` and every `v-defaults-provider`, because a global
`variant`, `density`, or `hide-details` setting changes how each instance
behaves without appearing in its markup.

### 2. Capture the journey before replacing it

Pick one complete journey and record the accessible name, role, state,
focus order, model values, validation messages, and result. Vuetify
behaviors to capture include `v-form` validation timing (`validate-on`),
`v-dialog` activator wiring, `persistent` dialogs, focus return, and
scroll lock, `v-menu` and `v-tooltip` open delays and `location`,
`v-snackbar` timeout and stacking, and `v-data-table` sort, page, and
selection state.

Write tests with Vue Testing Library at the user boundary, querying by role
and name. Avoid `.v-` class selectors, which disappear with Vuetify.

### 3. Map each Vuetify component to a Lily candidate

Verify each candidate against the binding's `index.ts` exports and the
component's props, models, and emits.

- **v-btn and v-btn-toggle** to Button, IconButton, ToggleButton, or
  ToggleGroup. `variant`, `color`, `size`, and `block` become application
  classes. `loading` needs `aria-busy` and a guard; `to` and `href` mean a
  link, not a button.
- **v-text-field, v-textarea, v-number-input, and v-file-input** to Field
  with TextInput, TextAreaInput, NumberInput, and FileInput. `label`,
  `hint`, and `error-messages` map to Field's label, description, and
  error. `counter` maps to TextAreaInputWithCharacterCounter or
  CharacterCounter. `clearable` and `prepend-inner-icon` need application
  markup.
- **v-select, v-autocomplete, and v-combobox** to a native select or Select,
  Combobox, and MultiSelect. Vuetify reads `item-title` and `item-value` and
  can `return-object`; preserve which one the model holds. `chips` become
  Tag elements in application markup.
- **v-checkbox, v-radio-group, v-switch, v-slider, and v-range-slider** to
  CheckboxInput, RadioGroup, SwitchButton, Slider or RangeInput, and
  RangeFieldset. Lily SwitchButton is a `role="switch"` button and does not
  submit a value.
- **v-otp-input, v-color-picker, v-date-picker, and v-rating** to
  OneTimePasswordInput, ColorInput, DateInput or a calendar composition, and
  FiveStarRatingRadioGroup.
- **v-dialog and v-bottom-sheet** to Dialog, AlertDialog, Sheet, or Drawer.
  **v-menu** to DropdownMenu, Menu, or Popover depending on content.
  **v-tooltip** to Tooltip.
- **v-snackbar** to Toast or Sonner. **v-alert** to Alert. **v-banner** to
  Banner. **v-empty-state** to EmptyState.
- **v-tabs with v-window, and v-expansion-panels** to TabBar with TabPanel,
  and AccordionList or Collapsible.
- **v-data-table, v-data-table-server, and v-pagination** to DataTable with
  its parts and PaginationNav. Move sort, filter, page, and selection state
  into the component or store that owns the data.
- **v-breadcrumbs, v-stepper, v-treeview, v-timeline, and v-carousel** to
  BreadcrumbNav, StepList, TreeList or TreeNav, TimelineList, and Carousel.
- **v-card, v-chip, v-badge, v-avatar, v-divider, v-progress-linear,
  v-progress-circular, v-skeleton-loader, and v-toolbar** to Card, Tag,
  Badge, Avatar, Separator, ProgressBar, ProgressSpinner or ProgressCircle,
  Skeleton, and ToolBar.
- **v-app-bar and v-navigation-drawer** to Header, and Sidebar, Drawer, or
  SlideOutDrawer. Vuetify's layout system computes offsets between them;
  Lily does not, so rebuild the page frame with CSS grid.

Gaps to flag: `v-container`, `v-row`, `v-col`, `v-spacer`, `v-sheet`, and
`v-responsive` are layout, not components. `v-virtual-scroll` and
`v-infinite-scroll` have no Lily equivalent; keep a small library or local
adapter. `useDisplay()` breakpoints become media queries or a local
composable.

### 4. Rebuild composition, slots, and validation

Vuetify connects triggers through the `activator` slot, which passes
`props` to bind onto the trigger with `v-bind`. In Lily, the application
owns the open state, renders its own trigger, and binds `v-model:open` on
Dialog. Remove the activator slot and its `props` spread.

Vuetify validation runs `:rules` functions that return `true` or a message,
and `v-form` aggregates them with `validate()`, `reset()`, and
`resetValidation()`. Lily Field displays the error you pass it. Move the
rules into a composable or the form's validation library, compute one
error string per field, and decide when to show it. Wire the native form
`submit` and `reset` events instead of calling methods on a component ref.

Map Vuetify's `update:modelValue` and `update:` model events to Lily's
`v-model` bindings by reading each component's `defineModel` names, for
example `v-model:open` on Dialog.

### 5. Work through a validated text field

The source uses a Vuetify field with a rule and a persistent hint.

```vue
<v-text-field v-model="project" label="Project name"
  hint="Shown on the dashboard" persistent-hint variant="outlined"
  :rules="[(v) => !!v || 'Enter a project name']" class="mb-4" />
```

The Lily Vue version uses Field for the label, description, and error, and
TextInput for the value. Field links its label to `input-id` and renders the
description and error with IDs derived from it; connect them to the input
with `aria-describedby`.

```vue
<script setup lang="ts">
import { computed, ref } from "vue"
import { Field, TextInput } from "@lilydesignsystem/vue-headless"

const project = ref("")
const touched = ref(false)
const error = computed(() =>
  touched.value && !project.value ? "Enter a project name" : undefined)
</script>

<template>
  <Field label="Project name" input-id="project"
    description="Shown on the dashboard" :error="error" class="project-field">
    <TextInput id="project" v-model="project" required
      :aria-invalid="error ? 'true' : undefined"
      :aria-describedby="error ? 'project-desc project-error' : 'project-desc'"
      @blur="touched = true" />
  </Field>
</template>
```

Check the differences. Lily Field renders the description after the label
and before the input, while Vuetify puts the hint below; adjust in the
theme if position matters. Vuetify's default `validate-on` validates on
input; this version shows the error after blur, so agree the timing. The
`mb-4` utility class becomes spacing in application CSS on
`project-field`. The strings come from the application's translations.

### 6. Transfer the Vuetify look

Lily has no Vuetify or Material Design theme, so decide whether to build a
custom Lily theme or adopt one from `@lilydesignsystem/themes`. If the look
stays, map the `createVuetify()` theme colors (`primary`, `secondary`,
`surface`, `error`, and the rest), which Vuetify exposes as
`--v-theme-` RGB triplets, to Lily theme tokens in one table. Replace
`useTheme()` switching with Lily's `data-theme` attribute or ThemeProvider.

Replace utility classes (`ma-`, `pa-`, `d-flex`, `text-h5`, `bg-primary`,
`elevation-`, `rounded-`) with application CSS, because Lily ships no
utilities. Replace `density` with explicit sizes. Remove the
`vuetify/styles` import and Sass `settings` overrides only after the last
Vuetify component is gone, and check that no remaining markup depends on
Vuetify's CSS reset.

### 7. Replace icons and locale

Vuetify resolves icon names such as `mdi-account` through its icon set and
`v-icon`. Replace each with inline SVG or Lily Icon, decide whether it is
decorative, and remove the font or icon package when unused. Vuetify also
supplies translated built-in strings (for example data table and
pagination labels) through its locale adapter; move those into the
application's translation files, because Lily takes all text from the
application.

### 8. Verify and retire Vuetify

Run type checks, unit tests, and browser tests after each slice, including
server rendering and hydration for Nuxt. Test keyboard, pointer, touch,
screen readers, narrow screens, and supported themes. Compare model
values, validation messages, focus traces, and announcements.

Search again for `<v-` tags, `vuetify` imports, composables, utility
classes, `--v-theme-` properties, and `mdi-` names. When nothing uses
Vuetify, remove `createVuetify()`, the `v-app` wrapper, the Vite or Nuxt
plugin, and the packages with the existing package manager.

## Output format

Deliver the change and its verification for an implementation, ordered
slices for a plan, or highest-impact gaps first for a review. Use one entry
per interaction.

```text
Interaction / entry point
Vuetify component, props, global defaults, and evidence
Lily component, native element, or adapter
v-model, slot, and validation translation
Theme, utility class, and layout transfer
Before and after checks, including validation timing and keyboard paths
Intentional differences, unresolved gaps, and rollback
```

## Ground rules

- Keep validation rules and business logic in the application, not in wrappers.
- Keep labels, hints, errors, and built-in strings in the application's translations.
- Use Lily APIs verified in the installed version; label proposed additions.
- Account for global defaults before judging a component's behavior.
- Restrict changes to the requested scope and report untested cases.

## Self-check before answering

- Does each former `:rules` array now produce the same messages at an agreed time?
- Do models hold the same values, including `return-object` selections?
- Does each former activator still open its overlay and receive focus back?
- Are hints and errors connected to inputs with `aria-describedby`?
- Has every utility class and layout component been replaced with CSS?
- Which Vuetify packages, plugins, and classes remain, and why?

## Common pitfalls

- Missing auto-imported `v-` components because no import statement names them.
- Ignoring `createVuetify()` defaults that changed density, variant, or details.
- Dropping `v-form` validation without a replacement for `validate()` and `reset()`.
- Removing `v-app` while some views still depend on the layout system.
- Leaving spacing utility classes that no longer resolve to any CSS.
- Mapping `v-switch` to SwitchButton and losing the submitted value.

## Example prompt

> Replace the Vuetify project settings page with Lily Vue. Keep the field
> validation messages, the confirm dialog, and the data table sorting, and
> replace the spacing utility classes with our own CSS. Show that keyboard
> users can open and dismiss the dialog and that the saved payload is
> unchanged. Flag anything that still needs Vuetify.

## Learn more

- [Vuetify documentation](https://vuetifyjs.com/) covers components, the layout system, and configuration.
- [Vuetify theme configuration](https://vuetifyjs.com/en/features/theme/) explains theme colors and CSS variables.
- [Vuetify form validation](https://vuetifyjs.com/en/components/forms/) explains rules and `v-form` methods.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog and themes. Check them against the selected package.
- [[lily-design-system-vue]] covers the target binding; [[vue-programming]] covers Vue itself.
- [[ui-framework-from-material-ui-into-lily]] and [[ui-framework-from-angular-material-into-lily]] cover other Material Design libraries.
- [[accessibility-testing]], [[screen-reader-testing]], and [[visual-testing]] cover complementary checks.
