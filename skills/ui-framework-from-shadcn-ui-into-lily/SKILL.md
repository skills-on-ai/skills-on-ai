---
name: ui-framework-from-shadcn-ui-into-lily
description: Use when replacing shadcn/ui copy-in components (files under components/ui built on Radix UI or Base UI, styled with Tailwind CSS, cn, and class-variance-authority) with Lily Design System components and a Lily theme, or reviewing such a conversion. Covers the vendored files, their third-party helpers such as Sonner, vaul, cmdk, and react-hook-form, and the CSS variable theme. Use [[ui-framework-from-radix-ui-into-lily]] or [[ui-framework-from-base-ui-into-lily]] for the underlying primitives without shadcn files, and [[lily-design-system-react]] for the target binding.
---

# UI Framework from shadcn/ui into Lily

Replace shadcn/ui components with Lily Design System components while
keeping what people can do. shadcn/ui is not a dependency in the usual
sense: its CLI copies source files into the project, usually
`components/ui/*.tsx`, and the team then owns and often edits them. Each
file wraps a headless primitive (Radix UI in most projects, Base UI in
newer ones) and adds Tailwind classes, variants built with
class-variance-authority (`cva`), and a `cn()` helper. Some files wrap
other libraries instead. The conversion therefore has three layers:
behavior from the primitive, local edits to the vendored file, and
appearance from Tailwind and CSS variables.

For an implementation request, change the code and run the checks. For a
plan or review, use the same method to list decisions and missing
evidence. Keep routing, data access, React, and Tailwind itself stable
unless changing them is in scope.

## Input required

- `components.json`, the `components/ui` folder (or its configured alias),
  `lib/utils` with `cn()`, and the global stylesheet with the theme
  variables.
- The git history of each vendored file, to tell upstream code from local
  edits.
- The underlying primitive library and versions in the lockfile.
- The target Lily binding (normally `@lilydesignsystem/react-headless`),
  its installed version, and the theme decision.
- Supported browsers, input methods, languages, and rendering modes.

## Questions to ask first

Inspect the repository first. Ask only unresolved questions that change
the work, in one batch.

1. Which components or journeys are in scope, and is Tailwind staying?
2. Should the current look stay, or should a Lily theme replace the shadcn CSS variables?
3. Which local edits to vendored files encode product decisions that must survive?
4. Are forms built with the shadcn Form helpers and react-hook-form, and must validation messages stay identical?
5. Which variants (`variant`, `size`) and `className` overrides do callers rely on?

## Method

### 1. Find the real dependency boundary

A shadcn project imports from its own aliases, so package searches alone
miss most uses. Read `components.json` for the aliases and style, then
search the vendored folder, its callers, and the libraries it wraps.
Adapt these read-only searches to the tree.

```sh
rg -n '@/components/ui/|components/ui/' --glob '!components/ui/**'
rg -n '"radix-ui"|@radix-ui/|@base-ui|class-variance-authority|tailwind-merge|clsx'
rg -n 'sonner|vaul|cmdk|react-hook-form|@hookform/resolvers|react-day-picker|embla-carousel|input-otp|react-resizable-panels|recharts|next-themes'
rg -n 'cva\(|buttonVariants|badgeVariants|cn\(' components lib
rg -n 'data-slot=|data-\[state|data-\[slot|--(background|foreground|primary|ring|radius)'
```

Diff each vendored file against the upstream version recorded for the
project, or read its history. A local edit (an extra prop, a changed
default, a loading state) is a requirement to carry over, not noise.
Note which files a caller uses directly and which only other vendored
files use.

### 2. Capture an interaction before replacing it

Pick one complete journey and record the accessible name, role, state,
focus sequence, submitted data, and result. Include the behaviors the
primitive supplies under the shadcn styling: focus return after a dialog,
typeahead in a menu, dismissal on outside press, and the visually hidden
"Close" label inside `DialogContent`. Capture error, loading, and empty
states with screenshots, because shadcn variants often differ only by
class.

Write the regression test at the user boundary: query by role and name,
press keys, and read `FormData`. Do not assert on Tailwind classes.

### 3. Map each shadcn file to a Lily candidate

Verify every candidate against the installed exports. These names come
from the Lily React headless catalog.

| shadcn/ui file | Lily candidate | Notes |
| --- | --- | --- |
| button | Button | `variant` and `size` become classes or data attributes the theme styles. |
| dialog | Dialog | Name it with `label` or `aria-labelledby`; add the close button yourself. |
| alert-dialog | AlertDialog | `title`, `description`, and action children. |
| sheet | Sheet | Same `side` values. |
| drawer (vaul) | Drawer | Drag to dismiss and snap points have no Lily equivalent. |
| dropdown-menu | DropdownMenu with MenuItem | Lily renders the trigger. |
| context-menu, menubar | ContextMenu, MenuBar | Check submenus. |
| navigation-menu | NavigationMenu | Compare viewport behavior. |
| popover, hover-card, tooltip | Popover, HoverCard, Tooltip | Positioning becomes theme or adapter work. |
| select | Select (native) or Listbox | Native select first. |
| combobox (popover plus command) | Combobox | Lily owns the input and listbox wiring. |
| command (cmdk) | Command | Compare filtering and scoring. |
| input, textarea, label | TextInput, TextAreaInput, Label | Or a specific input such as EmailInput. |
| field, form | Field, Form | See step 5 for react-hook-form. |
| checkbox, radio-group, switch | CheckboxInput, RadioGroup with RadioInput, SwitchButton | SwitchButton submits nothing on its own. |
| slider, progress | Slider, Progress or ProgressBar | Native range and progress elements. |
| toggle, toggle-group | ToggleButton, ToggleGroup | |
| tabs | TabBar, TabBarButton, and TabPanel | Caller owns the selected tab. |
| accordion, collapsible | AccordionList with AccordionListItem, Collapsible | `<details>` based. |
| sonner | Sonner with Toast | Lily gives regions, not a toast queue. |
| alert, badge, card, avatar, separator, skeleton, kbd | Alert, Badge, Card, Avatar, Separator, Skeleton, Kbd | Mostly markup and theme. |
| table, data table recipe | Table or DataTable | TanStack Table logic stays in the app. |
| breadcrumb, pagination | BreadcrumbNav, PaginationNav | |
| calendar, date picker | CalendarTable, DateInput, DateField, or CalendarRangePicker | Compare locale and range rules. |
| input-otp | PinInputDiv | Compare paste and autofill. |
| carousel, resizable, sidebar, scroll-area, aspect-ratio | Carousel, Resizable, Sidebar, ScrollArea, AspectRatioContainer | Check each against the gesture and persistence it needs. |
| chart | AreaChart and related chart components | Compare data, legends, and tooltips with care. |

Where Lily has no counterpart, keep a native element or a small local
adapter, name the missing behavior, and keep the shadcn file until its
last caller moves.

### 4. Keep the component API, replace its insides

The cheapest migration is often to keep each `components/ui` file name
and its exported API, and swap the implementation to Lily. Callers keep
`<Button variant="destructive">` while the file now renders Lily
Button with a variant class. This makes slices small and reversible.
Use it only where the shadcn API matches Lily's model; a compound API
such as `DialogTrigger` plus `DialogContent` does not map cleanly to a
Lily Dialog that the caller opens with state, and wrapping it hides that
difference.

Translate `asChild` (Radix) or `render` (Base UI) by deciding which
element owns activation. A `DialogTrigger asChild` around a Button becomes
a plain Button that sets `open`. Translate `onOpenChange`,
`onValueChange`, and `onCheckedChange` into Lily `onChange` callbacks,
which receive the new value. Review each `cva` variant: keep it as a
class name only if the theme will style it, otherwise drop it.

### 5. Work through a dialog with a form

This shadcn dialog uses the copied Radix-based files.

```tsx
import { Button } from "@/components/ui/button"
import { Dialog, DialogContent, DialogDescription, DialogFooter,
  DialogHeader, DialogTitle, DialogTrigger } from "@/components/ui/dialog"

export function EditProfile({ t }: { t: Record<string, string> }) {
  return (
    <Dialog>
      <DialogTrigger asChild><Button variant="outline">{t.edit}</Button></DialogTrigger>
      <DialogContent className="sm:max-w-md">
        <DialogHeader>
          <DialogTitle>{t.title}</DialogTitle>
          <DialogDescription>{t.help}</DialogDescription>
        </DialogHeader>
        <ProfileForm id="profile" />
        <DialogFooter><Button type="submit" form="profile">{t.save}</Button></DialogFooter>
      </DialogContent>
    </Dialog>
  )
}
```

The Lily version moves the open state to the caller and makes the hidden
close button explicit, with text from the application.

```tsx
import { useState } from "react"
import { Button, Dialog } from "@lilydesignsystem/react-headless"

export function EditProfile({ t }: { t: Record<string, string> }) {
  const [open, setOpen] = useState(false)
  return (
    <>
      <Button className="outline" onClick={() => setOpen(true)}>{t.edit}</Button>
      <Dialog open={open} onChange={setOpen} aria-labelledby="profile-title"
        aria-describedby="profile-help">
        <h2 id="profile-title">{t.title}</h2>
        <p id="profile-help">{t.help}</p>
        <ProfileForm id="profile" />
        <Button type="submit" form="profile">{t.save}</Button>
        <Button label={t.close} onClick={() => setOpen(false)}>×</Button>
      </Dialog>
    </>
  )
}
```

Lily Dialog opens a native `<dialog>` with `showModal()`, traps Tab,
closes on Escape through the `cancel` event, returns focus to the opener,
and unmounts its children when closed. A draft in `ProfileForm` is
lost on close, so lift it if it must survive. If the submit handler
closes the dialog on success, keep that in the caller and test that a
failed save keeps the dialog open.

For forms built with the shadcn `Form`, `FormField`, `FormItem`,
`FormLabel`, `FormControl`, and `FormMessage` helpers, keep
react-hook-form and its resolver. Replace the helpers with Lily Field,
passing the field's error message to `error`. Field links its label with
`htmlFor` but does not set `aria-describedby` or `aria-invalid` on the
child, so set them on the input yourself, using the `-desc` and `-error`
suffixes Field adds to `inputId`. Newer shadcn releases also ship a
`field` component; check which one the project uses.

### 6. Replace third-party helpers deliberately

Several shadcn files wrap libraries that are not primitives:

- **Sonner.** The app calls `toast()` from `sonner` anywhere. Lily Sonner
  and Toast provide labelled live regions, not a global queue, timers, or
  swipe dismissal. Write a small local store that renders Toast children
  inside one Sonner region, or keep the `sonner` package as a declared gap.
  Test that messages are announced once and that timed messages can be
  paused or reread where the content requires it.
- **vaul (Drawer).** Drag gestures and snap points need an adapter or an
  agreed loss. Lily Drawer is a modal `<dialog>`.
- **cmdk (Command).** Compare filtering, ranking, grouping, and the empty
  state with Lily Command or Combobox before switching.
- **react-day-picker, embla-carousel, react-resizable-panels, recharts,
  input-otp.** Treat each as its own migration with its own checks.

### 7. Transfer the theme and the Tailwind classes

shadcn themes live in CSS variables such as `--background`,
`--foreground`, `--primary`, `--primary-foreground`, `--muted`,
`--border`, `--ring`, and `--radius`, with a `.dark` override and,
with Tailwind v4, an `@theme inline` block that exposes them as
utilities. Lily headless components ship no CSS. Choose one path per
slice:

- Keep the shadcn variables and Tailwind, and put the same utility
  classes on Lily components through `className`. Rewrite state variants
  such as `data-[state=open]:` and `data-[state=checked]:` to
  `aria-expanded:`, `aria-checked:`, `open:`, or arbitrary variants that
  match the Lily DOM.
- Adopt a theme from `@lilydesignsystem/themes`, which styles the
  kebab-case root classes Lily renders, such as `.button` and `.dialog`,
  and map brand colors into that theme. Then remove the matching utility
  classes and `cva` variants.

Check dark mode: `next-themes` toggles a class on the root element, and
the chosen theme must respond to the same signal or be switched another
way. Test forced colors, reduced motion, focus rings, and 200% zoom.
Remove `tailwindcss-animate` or `tw-animate-css` only after nothing uses
their classes. Icons from `lucide-react` can stay; Lily ships no icon set.

### 8. Verify and retire the vendored files

Run type checks, component tests, and production browser tests after
each slice, with keyboard, mouse, touch, and narrow screens in every
supported engine. Confirm screen reader output where names or
announcements changed.

Delete a `components/ui` file only when nothing imports it. Then remove
the primitives and helper libraries it alone used, and `cn()`,
`class-variance-authority`, `tailwind-merge`, and `clsx` only when no
remaining code calls them. Update `components.json` or remove it if the
CLI will no longer be used, so nobody re-adds a converted file by
accident.

## Output format

For an implementation, deliver the change and summarize verification.
For a plan, order slices by dependency and risk. For a review, report
the highest-impact gaps first, one entry per interaction.

```text
Interaction / entry point
shadcn file, local edits, and the primitive or library it wraps
Lily component, native element, or adapter
State owner, trigger element, and callback translation
Variants and classes kept, rewritten, or replaced by the theme
Form payload, focus, and announcement checks before and after
Intentional differences, unresolved gaps, and rollback
```

## Ground rules

- Treat local edits to vendored files as requirements until someone says otherwise.
- Verify every Lily export and prop in the installed package.
- Keep labels, the screen-reader-only close text, and translations under application control.
- Do not remove a helper library while any file still imports it.
- Keep behavior changes and visual changes in separate, reviewable steps.

## Self-check before answering

- Does each former `asChild` trigger render exactly one interactive element?
- Are dialog names, descriptions, and the close control present and translated?
- Do forms submit the same fields and show the same errors in the same places?
- Do toasts announce once and stay readable long enough?
- Which `data-[state]` variants or `cva` classes now match nothing?
- Which vendored files and libraries remain, and who still uses them?

## Common pitfalls

- Replacing the Radix import inside a vendored file and assuming the shadcn API still holds.
- Losing a local edit because the file was treated as upstream code.
- Dropping the hidden "Close" label or the dialog description.
- Leaving `data-[state=open]` utilities that silently stop matching.
- Treating Lily Sonner as a drop-in for the `toast()` function.
- Removing `cn()` or Tailwind plugins while other files still use them.

## Example prompt

> Our app uses shadcn/ui with Radix and Tailwind v4. Replace the button,
> dialog, dropdown-menu, and sonner files with Lily, keep the current
> brand colors in a Lily theme, and show that the profile form submits
> the same data and announces success once.

## Learn more

- [shadcn/ui documentation](https://ui.shadcn.com/docs) describes the CLI, `components.json`, and each component.
- [shadcn/ui theming](https://ui.shadcn.com/docs/theming) lists the CSS variables.
- [Lily Design System](https://lilydesignsystem.com/) provides the component catalog and themes. Check them against the installed package.
- [[lily-design-system-react]] covers the React binding.
- [[ui-framework-from-radix-ui-into-lily]] and [[ui-framework-from-base-ui-into-lily]] cover the underlying primitives.
- [[accessibility-testing]], [[screen-reader-testing]], and [[visual-testing]] cover complementary checks.
