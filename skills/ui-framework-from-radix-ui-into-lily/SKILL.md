---
name: ui-framework-from-radix-ui-into-lily
description: Use when replacing Radix UI Primitives (the radix-ui package or @radix-ui/react-* packages), their Slot and asChild composition, or local wrappers around them with Lily Design System components, or reviewing such a conversion for behavior, accessibility, form data, and styling. Keep the current web framework unless a change is requested. Use [[ui-framework-from-shadcn-ui-into-lily]] when the Radix parts arrived as shadcn/ui copy-in files, [[ui-framework-from-base-ui-into-lily]] for Base UI, and [[lily-design-system-react]] for the target binding itself.
---

# UI Framework from Radix UI into Lily

Replace Radix UI Primitives with the smallest Lily Design System
composition that keeps what people can do. Radix splits each widget into
many parts (Root, Trigger, Portal, Overlay, Content, Item, and more) that
share context, and it lets any part merge its behavior onto a child with
`asChild`. Lily components are usually one element with a few props,
built on native HTML such as `<dialog>`, `<details>`, `<select>`, and
the Popover API. The conversion is mostly a matter of collapsing parts,
moving state to the caller, and rewriting `data-state` selectors.

For an implementation request, change the code and run the checks. For a
plan or review, use the same method to list decisions and missing
evidence. Keep routing, data access, styling tools, and React itself
stable unless changing them is in scope. Radix Themes (`@radix-ui/themes`)
is a styled layer on top of the primitives. Treat its components as
styled wrappers: convert behavior with this skill and appearance with a
Lily theme.

## Input required

- The Radix imports, local wrapper components, their consumers, styles,
  and tests.
- The resolved versions in the lockfile: the unified `radix-ui` package,
  individual `@radix-ui/react-*` packages, or both.
- The target Lily binding (normally `@lilydesignsystem/react-headless`),
  its installed version, and any theme or visual requirements.
- Supported browsers, input methods, languages, text direction, and
  rendering modes (client only, server rendering, or streaming).
- The boundary of the change and the behavior that must survive it.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions that change
the work, in one batch.

1. Which components or user journeys are in scope?
2. Should the current appearance stay, or is a Lily theme part of the change?
3. Which wrapper props, `data-*` selectors, or CSS variables do other teams or tests consume?
4. Do any forms rely on the hidden inputs Radix renders for Checkbox, Switch, RadioGroup, Slider, or Select?
5. Which browsers must work, given that Lily relies on native `<dialog>` and the Popover API?

## Method

### 1. Find the real dependency boundary

Start with `package.json`, the lockfile, and re-export barrels. Radix
can arrive as the unified `radix-ui` package (`import { Dialog } from
"radix-ui"`) or as one package per primitive (`import * as Dialog from
"@radix-ui/react-dialog"`). Both forms may coexist. Follow each wrapper
to an ordinary use and its most demanding use. Adapt these read-only
searches to the tree.

```sh
rg -n '"radix-ui"|@radix-ui/react-|@radix-ui/themes|@radix-ui/react-icons'
rg -n 'asChild|<Slot|Slottable|forceMount|onOpenChange|onValueChange|onCheckedChange'
rg -n 'onOpenAutoFocus|onCloseAutoFocus|onEscapeKeyDown|onPointerDownOutside|onInteractOutside'
rg -n 'data-\[state|\[data-state|data-highlighted|data-side|--radix-'
rg -n 'Tooltip\.Provider|Toast\.Provider|DirectionProvider|Portal container'
```

Treat matches as leads and check the import behind each symbol. Record
providers mounted far from the component, such as a single
`Tooltip.Provider` with a shared `delayDuration`, a `Toast.Provider` with
its viewport, or a `DirectionProvider` for right-to-left text.

### 2. Capture an interaction before replacing it

Pick one complete journey and record the accessible name, role, state,
focus sequence, submitted data, and result. Radix supplies a lot
silently: focus moves into Content on open, returns to the Trigger on
close, typeahead in menus, roving focus in tabs and radio groups,
scroll locking, and `aria-hidden` on siblings of a modal. Write down
which of these each journey depends on.

Write a regression test at the user boundary: query by role and name,
press keys, and read `FormData`. Avoid `data-state` in tests unless the
attribute is a documented integration point that will also be migrated.

### 3. Map each primitive to a Lily candidate

Check each candidate against the installed package exports before using
it. These mappings come from the Lily React headless catalog.

| Radix primitive | Lily candidate | Notes |
| --- | --- | --- |
| Dialog | Dialog | Native `<dialog>` with `showModal()`; `label` or `aria-labelledby` names it. |
| AlertDialog | AlertDialog | Takes `title` and `description` props; actions are children. |
| Dialog used as a side panel | Sheet or Drawer | Both take `side`. |
| DropdownMenu | DropdownMenu with MenuItem | Lily renders its own trigger from `label` or `trigger`. |
| ContextMenu | ContextMenu with ContextMenuItem | Verify pointer and keyboard opening. |
| Menubar | MenuBar with MenuBarButton | Check submenu support before relying on it. |
| NavigationMenu | NavigationMenu | Compare viewport and indicator behavior. |
| Popover | Popover | Native `popover="auto"`; trigger uses `commandfor`. |
| HoverCard | HoverCard | Make the content reachable without a pointer. |
| Tooltip | Tooltip | `triggerId` wires hover, focus, and Escape. |
| Select | Select (native) or Listbox | Native select first; Listbox for rich options. |
| Checkbox | CheckboxInput | Native input, so form data comes for free. |
| RadioGroup | RadioGroup with RadioInput | RadioGroup is a `<fieldset>`. |
| Switch | SwitchButton | A `<button role="switch">` with no hidden input. |
| Slider | Slider or RangeInput | Native range input; one thumb. |
| Toggle, ToggleGroup | ToggleButton, ToggleGroup | ToggleGroup is a labelled container only. |
| Toolbar | ToolBar with ToolBarButton | Check arrow key handling. |
| Tabs | TabBar, TabBarButton, and TabPanel | The caller owns the selected value. |
| Accordion | AccordionList with AccordionListItem | `<details>` based. |
| Collapsible | Collapsible | `<details>` and `<summary>`. |
| Toast | Toast inside Sonner | Lily gives live regions, not a queue. |
| Avatar | Avatar | Check image fallback timing. |
| Progress | Progress or ProgressBar | Native `<progress>` for Progress. |
| ScrollArea | ScrollArea | Native scrolling; custom scrollbars become theme work. |
| Separator, Label | Separator, Label | Direct. |
| AspectRatio | AspectRatioContainer | Or the CSS `aspect-ratio` property. |
| VisuallyHidden, AccessibleIcon | ScreenReaderSpan | The theme must supply the visually hidden rule. |
| Form | Form with Field | Radix Form validity messages need a manual port. |
| One-time Password Field (preview) | PinInputDiv | Compare paste and autofill behavior. |

Radix `Slot`, `Portal`, `DirectionProvider`, and `Tooltip.Provider` have
no Lily counterpart and usually need none: native top-layer elements do
not need a portal, and direction comes from the `dir` attribute. Classify
anything else as a native element, a small local adapter, or an
unresolved gap, and keep the Radix version working for a gap when the
migration can be staged.

### 4. Collapse parts and replace asChild

Draw the Radix tree for each widget, then the Lily tree. A typical
Dialog has Root, Trigger, Portal, Overlay, Content, Title, Description,
and Close. In Lily, the caller holds `open`, an ordinary Button sets it,
Dialog renders the `<dialog>`, and the heading, description, and close
button are plain children. The browser's `::backdrop` replaces Overlay.

`asChild` merges props, handlers, and the ref onto the child element. When
the child was a Next.js `Link`, a router link, or a custom Button, decide
which element now owns activation. Lily DropdownMenu renders its own
trigger button, so pass trigger content through `trigger` instead of
nesting another button. For Popover, put `command="toggle-popover"` and
`commandfor` on the existing button, and check that the supported
browsers honor invoker commands, or open it from a click handler.

Translate callbacks by meaning, not by name. Radix `onOpenChange`,
`onValueChange`, and `onCheckedChange` receive a value; Lily mostly uses
`onChange` with a value (Combobox also has `onOpenChange`). Radix lets a
caller veto focus or dismissal with `event.preventDefault()` inside
`onOpenAutoFocus`, `onCloseAutoFocus`, `onEscapeKeyDown`, or
`onPointerDownOutside`. Lily has no such hooks. Map "never dismiss on
Escape" to Dialog `dismissible={false}`, and rebuild other vetoes as a
local adapter with a test that proves the old behavior.

`forceMount` kept Radix content in the DOM while closed, often for exit
animations or to keep form state. Lily Dialog, Sheet, and Drawer remove
their content when closed. Move draft state up to the caller if it must
survive a close.

### 5. Work through a switch inside a form

This Radix switch submits `alerts=on` when checked, because Radix
renders a hidden checkbox input inside a form.

```tsx
import { Switch } from "radix-ui"

type Props = { on: boolean; onChange: (on: boolean) => void; text: string }

export function AlertsSwitch({ on, onChange, text }: Props) {
  return (
    <div className="row">
      <label htmlFor="alerts">{text}</label>
      <Switch.Root id="alerts" name="alerts" checked={on}
        onCheckedChange={onChange} className="switch">
        <Switch.Thumb className="switch-thumb" />
      </Switch.Root>
    </div>
  )
}
```

Lily SwitchButton is a `<button type="button" role="switch">` that sets
`aria-checked` and `aria-label` from `label`, so it contributes nothing to
`FormData`. Keep the payload with an explicit hidden input.

```tsx
import { SwitchButton } from "@lilydesignsystem/react-headless"

type Props = { on: boolean; onChange: (on: boolean) => void; text: string }

export function AlertsSwitch({ on, onChange, text }: Props) {
  return (
    <div className="row">
      <span aria-hidden="true">{text}</span>
      <SwitchButton id="alerts" label={text} checked={on} onChange={onChange} />
      {on && <input type="hidden" name="alerts" value="on" />}
    </div>
  )
}
```

The visible text and the accessible name come from the same translated
string, so voice control users can say what they see. Style
`.switch-button[aria-checked="true"]` instead of
`.switch[data-state="checked"]`, and draw the thumb with a pseudo-element
because Lily renders no thumb child. Test both states with `FormData`,
a form reset, and keyboard Space and Enter. If the form previously relied
on reset clearing the switch, handle the `reset` event in the caller.

### 6. Test overlays, positioning, and layers

Radix positions Popover, DropdownMenu, Select, HoverCard, and Tooltip
content with Floating UI and exposes `data-side`, `data-align`, and
variables such as `--radix-popover-trigger-width` and
`--radix-dropdown-menu-content-available-height`. Lily headless
components do not position anything. Decide on CSS anchor positioning
with a fallback, or a small positioning adapter, and test near each
viewport edge, at 200% zoom, and with long labels.

Open a menu inside a dialog, a dialog above a dialog, and a toast while a
modal is open. Escape must close only the top layer. Tab and Shift+Tab
must stay in the top modal. Native top-layer elements change stacking:
remove `z-index` rules written to win against Radix portals once nothing
depends on them.

### 7. Transfer styling without changing semantics

Inventory every selector that depends on Radix: `[data-state="open"]`,
`[data-state="checked"]`, `[data-highlighted]`, `[data-disabled]`,
`[data-orientation]`, `[data-side]`, and `data-[state=open]:` Tailwind
variants. Rewrite each against the Lily DOM, preferring ARIA and native
state: `[aria-checked="true"]`, `[aria-expanded="true"]`,
`details[open]`, `dialog[open]`, `:popover-open`, `[aria-selected="true"]`,
and `:focus-visible`. Accordion and Collapsible height animations that
read `--radix-accordion-content-height` or
`--radix-collapsible-content-height` need a new approach for
`<details>`, such as `::details-content` where supported, or no
animation under reduced motion.

Lily headless packages ship no CSS, and every root carries a kebab-case
class such as `.dialog` or `.switch-button`. Either keep existing
stylesheets and retarget them at those classes, or adopt a theme from
`@lilydesignsystem/themes` and remove the old rules. Make the change of
behavior and the change of appearance separate, reviewable steps.
Replace `@radix-ui/react-icons` only if the design calls for it; Lily does
not ship an icon set, so icons stay an application choice.

### 8. Verify and retire the old dependency

Run type checks, component tests, and production browser tests after
each slice. Exercise keyboard, mouse, touch, narrow screens, and every
supported engine. Check screen reader output where names, roles, or
announcements changed, and say whether you heard speech or only
inspected the accessibility tree. Recheck server rendering and
hydration: Radix generates IDs with `useId`, and Lily does too, but
wrapper-generated IDs may differ.

Search again for `radix-ui`, `@radix-ui/`, `asChild`, `data-state`, and
`--radix-`. Remove providers that no longer wrap anything. When the last
consumer is gone, remove the packages with the existing package
manager, inspect the production bundle for leftovers, and confirm the
clean build and the rollback path.

## Output format

For an implementation, deliver the change and summarize verification.
For a plan, order slices by dependency and risk. For a review, report
the highest-impact behavior gaps first, one entry per interaction.

```text
Interaction / entry point
Radix parts used, providers, and evidence of current behavior
Lily component, native element, or adapter
State owner, trigger element, and callback translation
Form payload, focus, and dismissal checks before and after
Selectors and CSS variables rewritten
Intentional differences, unresolved gaps, and rollback
```

## Ground rules

- Verify every Lily export and prop in the installed package; do not assume Radix prop names carry over.
- Keep visible text, labels, and translations under application control.
- Preserve form payloads that Radix produced through hidden inputs.
- Give each open state, focus trap, and Escape handler one owner.
- Restrict changes to the requested scope and report untested cases.

## Self-check before answering

- Does every former `asChild` trigger now render exactly one interactive element?
- Do Checkbox, Switch, RadioGroup, Select, and Slider submit the same names and values?
- Do focus return, Escape, and outside press behave as before in stacked layers?
- Is every `data-state` selector and `--radix-` variable replaced or deliberately removed?
- Which Radix packages and providers remain, and who still uses them?

## Common pitfalls

- Wrapping a Lily Button in a Lily DropdownMenu trigger, creating a button inside a button.
- Losing the form value of a Switch or Select because the Radix hidden input disappeared.
- Dropping `onEscapeKeyDown` or `onPointerDownOutside` vetoes without noticing.
- Relying on `forceMount` behavior after Lily unmounts closed content.
- Leaving `data-state` styles that silently match nothing.
- Assuming Lily positions popups the way Radix did.

## Example prompt

> Replace our Radix DropdownMenu, Dialog, and Switch wrappers with Lily
> in the existing React app. Keep the current look by retargeting the
> CSS. Show that the settings form submits the same fields, Escape closes
> only the top layer, and focus returns to the menu trigger.

## Learn more

- [Radix Primitives documentation](https://www.radix-ui.com/primitives/docs/overview/introduction) describes each primitive's parts, props, and data attributes.
- [Radix composition guide](https://www.radix-ui.com/primitives/docs/guides/composition) explains `asChild` and Slot.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog and examples. Check them against the installed package.
- [[lily-design-system-react]] covers the React binding.
- [[ui-framework-from-shadcn-ui-into-lily]] covers shadcn/ui files built on Radix, and [[ui-framework-from-base-ui-into-lily]] covers Base UI.
- [[accessibility-testing]], [[screen-reader-testing]], and [[visual-testing]] cover complementary checks.
