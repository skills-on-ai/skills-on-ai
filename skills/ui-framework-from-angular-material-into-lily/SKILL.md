---
name: ui-framework-from-angular-material-into-lily
description: Use when replacing Angular Material components (@angular/material, mat- elements and directives, MatDialog, MatSnackBar, mat-form-field, mat-table) or Angular CDK behavior with Lily Design System Angular components, or reviewing a partial conversion for behavior, accessibility, forms, and styling parity. Differs from [[ui-framework-from-material-ui-into-lily]], which covers the React MUI library, because Angular Material relies on injectable services, directives, the CDK overlay, and Angular forms. Use [[lily-design-system-angular]] for the target binding and [[angular-programming]] for general Angular work.
---

# UI Framework from Angular Material into Lily

Replace Angular Material components with the smallest Lily Design System
composition that preserves what people can do. Angular Material is a
styled Material Design implementation built on the Angular CDK. Much of its
behavior arrives through injectable services (`MatDialog`, `MatSnackBar`,
`MatBottomSheet`), attribute directives (`mat-flat-button`, `matInput`,
`matTooltip`, `[matMenuTriggerFor]`), and the CDK overlay container at the
end of the document body. Lily's Angular binding,
`@lilydesignsystem/angular-headless`, ships standalone, signal-based
components with `lily-` selectors and no CSS.

For an implementation request, change the code and run the checks. For a
plan or review, use the same method to find decisions and missing evidence.
Keep routing, data services, and the Angular version stable unless changing
them is in scope.

## Input required

- The Angular, `@angular/material`, and `@angular/cdk` versions, and whether
  components use the M2 or M3 theming API.
- The components, services, directives, consumers, Sass theme files, and tests in scope.
- How forms are built: reactive forms (`formControlName`), template-driven
  forms (`ngModel`), or signals.
- The installed Lily Angular binding and the target theme.
- Supported browsers, input methods, languages, and rendering modes (SSR or
  hydration).

## Questions to ask first

Inspect the repository first. Ask only unresolved questions that change the
work, in one batch.

1. Which features or routes are in scope?
2. Must reactive forms keep their `FormControl` APIs, validators, and
   `ErrorStateMatcher` behavior?
3. Should the Material look stay, or is a Lily theme part of the change?
4. Which CDK features (drag and drop, virtual scroll, overlay, a11y) stay in use?
5. Which differences are acceptable, and how will we verify them?

## Method

### 1. Find the real Material and CDK boundary

Start with `package.json`, the lockfile, `angular.json` styles, Sass theme
files, and imports. Material reaches a codebase through module or standalone
imports, injected services, element selectors, attribute directives, and
theme mixins. Adapt these read-only searches.

```sh
rg -n '@angular/material|@angular/cdk' --glob '*.ts' --glob '*.json'
rg -n 'inject\(Mat(Dialog|SnackBar|BottomSheet)|MAT_DIALOG_DATA|MatDialogRef|afterClosed\(\)'
rg -n '<mat-[a-z-]+|mat-(flat|raised|stroked|icon)-button|matButton=|matInput|matTooltip|matMenuTriggerFor'
rg -n 'mat\.(theme|core|define-|[a-z-]+-overrides)|--mat-sys-|--mdc-|\.mat-mdc-'
rg -n 'cdkTrapFocus|LiveAnnouncer|FocusMonitor|cdkDrag|cdk-virtual-scroll|Overlay\b|BreakpointObserver'
```

Treat matches as leads. Separate Material components from CDK utilities:
CDK drag and drop, virtual scrolling, `LiveAnnouncer`, and
`BreakpointObserver` are not Material and can stay after Material is gone.
Record global CSS that targets `.mat-mdc-` or `.cdk-overlay-` classes.

### 2. Capture the journey before replacing it

Pick one complete journey and record the accessible name, role, state,
focus order, form value, validation messages, and result. Material
behaviors to capture include: `MatDialog` focus capture and restore
(`autoFocus`, `restoreFocus`), `disableClose`, backdrop click, Escape, the
`afterClosed()` result; `mat-form-field` error timing through
`ErrorStateMatcher` (by default after touch or submit); `mat-select`
typeahead and overlay positioning; and `MatSnackBar` live-region
announcements and action buttons.

Write tests with Angular Testing Library or the component harness at the
user boundary, querying by role and name. Material's component harnesses
(`MatButtonHarness`, `MatDialogHarness`) will stop working once the
component is replaced; rewrite those tests against roles first, so they
pass on both implementations.

### 3. Map each Material component to a Lily candidate

Verify each candidate against the binding's `index.ts` exports and the
component's inputs and models.

- **mat-button variants and mat-icon-button** to `lily-button`, or IconButton
  with an explicit `label`. Material's variant attribute becomes an
  application class. Links with `mat-button` stay anchors.
- **mat-form-field with matInput, mat-label, mat-hint, and mat-error** to
  Field with TextInput, TextAreaInput, NumberInput, EmailInput, or
  PasswordInput. `mat-hint` maps to Field's description; `mat-error` maps to
  its error. Material shows the error only when the control is in an error
  state; reproduce that timing in application code.
- **mat-select and mat-autocomplete** to a native select or Select, and
  Combobox. Preserve `compareWith` behavior for object values and the
  submitted value.
- **mat-checkbox, mat-radio-group, and mat-slide-toggle** to CheckboxInput,
  RadioGroup, and SwitchButton. Lily SwitchButton is a `role="switch"`
  button, not a form control.
- **MatDialog service** to a declarative `lily-dialog` or `lily-alert-dialog`
  in the opening component, with a `model()` `open` binding. Data passed by
  `MAT_DIALOG_DATA` becomes an input; the `afterClosed()` result becomes an
  ordinary method call.
- **MatSnackBar** to Toast, Sonner, or Notification with an application
  service that owns the queue. **MatBottomSheet** to Sheet or Drawer.
- **mat-menu with matMenuTriggerFor** to DropdownMenu or Menu. **matTooltip**
  to Tooltip.
- **mat-tab-group, mat-tab-nav-bar, and mat-expansion-panel** to TabBar with
  TabPanel, a navigation list for routed tabs, and AccordionList or
  Collapsible.
- **mat-table, mat-paginator, and matSort** to DataTable with its parts,
  and PaginationNav. Material's `MatTableDataSource` filters, sorts, and
  pages in memory; keep that logic in a service or component.
- **mat-chip-listbox, mat-chip-grid, mat-stepper, and mat-tree** to
  TagGroup or Tag with TagInputDiv, StepList, and TreeList or TreeNav.
- **mat-datepicker** to DateInput, DateField, or the Lily date-time picker
  package. Material uses a `DateAdapter`; check locale and parsing.
- **mat-toolbar, mat-sidenav, mat-list, mat-card, mat-divider, mat-progress-bar,
  mat-progress-spinner, mat-badge, mat-button-toggle-group, and mat-slider**
  to ToolBar, Sidebar or Drawer, a native list, Card, Separator, ProgressBar,
  ProgressSpinner, Badge, ToggleGroup or SegmentGroup, and Slider or RangeInput.

Gaps to flag: `mat-grid-list` and the CDK layout module are layout, not
components, and Lily has no layout utilities. Use CSS grid.

### 4. Rebuild forms, services, and events

Lily Angular form components expose their value through a `model()`
signal, so `[(value)]` binds two ways. Check whether the installed version
implements `ControlValueAccessor` before using `formControlName` or
`ngModel` on a Lily element; if it does not, write a small local directive
that bridges a `FormControl` to the `value` model, keep validators on the
`FormControl`, and name the test that would let you remove it.

Replace imperative services with declarative state in the component that
owns the decision. A service that opens dialogs from many places can stay,
but have it set a signal that a single host component binds to, rather
than recreating the CDK overlay.

Translate events: Material `(selectionChange)`, `(change)` with a
`MatCheckboxChange`, and `(opened)` and `(closed)` outputs become Lily model
updates. Read the binding's outputs and models rather than assuming names.

### 5. Work through a confirmation dialog

The source opens a dialog through the service and waits for its result.

```ts
const ref = this.dialog.open(ConfirmDeleteDialog, {
  data: { name: this.item().name },
})
ref.afterClosed().subscribe((ok) => { if (ok) this.delete() })
```

`ConfirmDeleteDialog` uses `mat-dialog-title`, `mat-dialog-content`, and two
buttons with `[mat-dialog-close]`. The Lily version keeps the dialog in the
component that owns the item and uses AlertDialog, whose `title` and
`description` inputs name and describe it.

```ts
import { Component, input, signal } from "@angular/core"
import { AlertDialog, Button } from "@lilydesignsystem/angular-headless"

@Component({
  selector: "app-delete-item",
  imports: [AlertDialog, Button],
  template: `
    <lily-button (click)="confirmOpen.set(true)">Delete</lily-button>
    <lily-alert-dialog [(open)]="confirmOpen" [title]="'Delete item?'"
      [description]="name() + ' will be removed.'">
      <lily-button (click)="confirmOpen.set(false)">Cancel</lily-button>
      <lily-button (click)="confirm()">Delete</lily-button>
    </lily-alert-dialog>`,
})
export class DeleteItem {
  readonly name = input.required<string>()
  readonly confirmOpen = signal(false)
  confirm() { this.confirmOpen.set(false); this.delete() }
  delete() { /* existing delete call */ }
}
```

Check the differences. The dialog opens with `showModal()` and focuses the
first focusable element, so Cancel receives initial focus; Material's
default `autoFocus` setting may have focused something else. Escape sets
`open` to false; there is no `disableClose` input, but the Lily Dialog has a
`dismissible` input, so use Dialog if Escape must not close it. Backdrop
clicks do not close a native modal dialog by default. Move the strings into
the application's translations rather than leaving them in the template.

### 6. Transfer the Material look

Lily has no Material Design theme, so decide whether to build a custom Lily
theme from the Material tokens or adopt a Lily theme. If the look stays,
map Material system tokens (`--mat-sys-primary`, `--mat-sys-surface`,
`--mat-sys-on-surface`, typography and shape tokens) to Lily theme tokens in
one table, and reproduce state layers, ripples, and elevation only where
they carry meaning. Replace density settings with explicit sizes.

Remove `mat.theme`, `mat.core`, and per-component override mixins only after
no Material component remains. Delete global CSS that targets `.mat-mdc-`
classes, `::ng-deep` overrides of Material internals, and the prebuilt theme
in `angular.json`.

### 7. Replace icons and overlays

`mat-icon` renders a ligature font or an SVG registered with
`MatIconRegistry`. Replace it with inline SVG or Lily Icon, decide whether
each icon is decorative, and remove the Material Symbols font link when
unused. Lily overlays use the native `<dialog>` and the Popover API rather
than the CDK overlay container, so check stacking with any remaining CDK
overlays during a staged migration.

### 8. Verify and retire Material

Run `ng build`, unit tests, and browser tests after each slice, including
server rendering and hydration if used. Test keyboard, pointer, touch,
screen readers, narrow screens, and supported themes. Compare form values,
validation messages, focus traces, and announcements.

Search again for `@angular/material` imports, `mat-` selectors and
directives, services, theme mixins, and harnesses. Remove
`@angular/material` with the existing package manager when unused, and keep
`@angular/cdk` only if CDK utilities remain. Check whether the animations
provider is still needed by anything else before removing it.

## Output format

Deliver the change and its verification for an implementation, ordered
slices for a plan, or highest-impact gaps first for a review. Use one entry
per interaction.

```text
Interaction / entry point
Material component, service, or directive and evidence
Lily component, native element, or adapter
Form integration and state owner (signal, FormControl, or service)
Theme token transfer
Before and after checks, including validation timing and keyboard paths
Intentional differences, unresolved gaps, and rollback
```

## Ground rules

- Keep validators and business rules in the application, not in component wrappers.
- Keep labels, hints, and error messages in the application's translations.
- Use Lily APIs verified in the installed version; label proposed additions.
- Keep CDK utilities that still serve a purpose; remove only what Material required.
- Restrict changes to the requested scope and report untested cases.

## Self-check before answering

- Does every reactive form control still validate, mark touched, and submit?
- Does each former `MatDialog` result reach the same code path?
- Do errors appear at the same moment as under `ErrorStateMatcher`?
- Does every dialog restore focus to its trigger on close?
- Do snackbars still announce, and can keyboard users reach their actions?
- Which Material packages, theme mixins, and selectors remain, and why?

## Common pitfalls

- Binding `formControlName` to a Lily element without a value accessor.
- Losing the `afterClosed()` result path when moving to a declarative dialog.
- Rewriting tests with Material harnesses, which break once Material is gone.
- Removing `@angular/cdk` while drag and drop or virtual scroll still use it.
- Leaving `::ng-deep` overrides and `.mat-mdc-` selectors in global styles.
- Showing errors on first render because Material's touched timing was not reproduced.

## Example prompt

> Replace the Angular Material account settings form and delete
> confirmation with Lily Angular. Keep the reactive form validators and
> payload, keep the current look with a custom Lily theme, and show that
> errors appear after blur and that focus returns to the Delete button.
> Flag any Material component that still needs an adapter.

## Learn more

- [Angular Material components](https://material.angular.dev/components/categories) documents components, services, and harnesses.
- [Angular CDK](https://material.angular.dev/cdk/categories) documents overlay, a11y, drag and drop, and scrolling.
- [Angular Material theming](https://material.angular.dev/guide/theming) explains the Sass theme API and system tokens.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog and themes. Check them against the selected package.
- [[lily-design-system-angular]] covers the target binding; [[angular-programming]] covers Angular itself.
- [[ui-framework-from-material-ui-into-lily]] covers Material UI for React; [[ui-framework-from-base-ui-into-lily]] covers Base UI.
- [[accessibility-testing]], [[screen-reader-testing]], and [[visual-testing]] cover complementary checks.
