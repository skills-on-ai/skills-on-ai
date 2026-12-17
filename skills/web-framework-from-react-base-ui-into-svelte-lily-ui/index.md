---
name: web-framework-from-react-base-ui-into-svelte-lily-ui
description: Use when planning, implementing, resuming, or reviewing a port from React with Base UI to Svelte with Lily Design System, including SvelteKit routes when present. Use [[web-framework-from-react-into-svelte]] for general framework conversion and [[lily-design-system-svelte]] for Lily package selection alone.
---

# Web Framework from React + Base UI into Svelte + Lily UI

Migrate a working user journey across two boundaries. React and Svelte
manage updates differently. Base UI and Lily can divide responsibility
for markup, state, and keyboard interaction differently too. Establish
which boundary changed when a test fails.

Use Svelte for component work. Apply the SvelteKit steps only when the
target uses it. For an existing port, first identify what already runs,
what still relies on React, and which changes have no verification.

## Input required

- Source and target revisions, local changes, manifests, lockfiles,
  build commands, supported versions, and repository instructions.
- The requested component, feature, routes, or applications. Include
  wrappers, stories, public interfaces, and shared modules.
- Existing behavioral tests, user journeys, designs, accessibility
  requirements, languages, and performance limits.
- Rendering and deployment constraints, data contracts, authentication
  model, navigation history, and recovery expectations.

## Questions to ask first

Derive answers from the code and supplied material. Ask only remaining
questions that affect the implementation, in one batch.

1. Which journeys must ship together, and which can migrate independently?
2. Is the target standalone Svelte, an existing host, or SvelteKit?
3. Which URLs, saved state, API payloads, and visual decisions must remain compatible?
4. Which dependency, theme, rendering, or backend changes are also in scope?
5. What evidence and rollback path are required before switching users?

## Method

### 1. Establish a trustworthy comparison

Identify the source revision, the migration starting point, and the
current target. Inspect staged, unstaged, and untracked files. If the
source advanced, review new fixes to accessibility, security, shared
styles, and user journeys before declaring parity. Preserve existing
work. Build the two versions separately with their own lockfiles.

Choose a small journey that crosses the important boundaries. A useful
example is opening a record from a list, editing a value, receiving a
validation error, correcting it, and returning to the list. Repeat with
Cancel, a slow response, and insufficient permissions where applicable.

Run the source tests first. Capture URLs, rendered names and roles,
keyboard focus, form values, network requests, persisted effects, and
screenshots. Distinguish a pre-existing failure from a regression. Write
one browser test that can run against either implementation with only
the entry URL or setup changed.

### 2. Trace ownership before translating code

Follow a user action from the DOM event through the component, state
owner, request, response, and next focus target. Search both public
imports and local wrappers. A design system copied into the application
can hide most of its Base UI dependencies.

```sh
rg -n '@base-ui/|@base-ui-components/|mergeProps|useRender|focusableWhenDisabled'
rg -n 'useEffect|useLayoutEffect|useSyncExternalStore|createContext|createPortal'
rg -n 'onOpenChange|onValueChange|onCheckedChange|aria-describedby|data-state'
```

For each piece of state, record who owns it, which changes should update
it, and which event resets it. Separate a server record, an editable
draft, validation feedback, URL filters, a session, and visual preferences.
Keep framework-independent domain functions, API clients, schemas, and
test fixtures when their contracts still fit.

Choose a migration boundary that can be built and reversed. Within a
feature, convert low-level controls first and then their consumers.
Replace context-dependent parts of a popup or form together. If both
frameworks must coexist, assign a DOM subtree to one renderer and pass
values and callbacks across its boundary. Unmount it when the host goes
away. Avoid two routers, form owners, or focus managers for one journey.

### 3. Express the state model in Svelte

For Svelte 5, use the following decisions. Verify the installed compiler
and package versions before selecting newer APIs.

- **Props and events.** Declare inputs with `$props()`. Pass typed
  callbacks for application events and use DOM event attributes such
  as `onclick` on native controls. Translate change payloads explicitly.
  A callback delivering a boolean has no `event.target`.
- **State and reducers.** Put changing local data in `$state`. Keep a pure
  reducer when it expresses valid transitions. Use `$derived` for computed
  values. Remove render-only memoization after checking whether function
  identity was part of a subscription or public contract.
- **Effects.** Follow the cause of the work. Run a save in its submit
  handler. Use `onMount` for browser setup and `$effect` for synchronization
  with external systems. Return cleanup synchronously. Cancel stale work
  or ignore its result after the owner changes.
- **Shared state.** Put reusable rune code in a `.svelte.ts` or
  `.svelte.js` module. Create state for its intended lifetime. Provide
  the instance through context with reactive properties or getters.
  Keep request-specific data out of server module singletons.
- **External subscriptions.** Create a subscriber or query observer once
  per owner. Read its reactive state in derived expressions. Test repeated
  refetches, unmount, and remount. A disposed service left in a module
  cache can make the next mount fail.
- **Children and refs.** Use typed snippets and `{@render}` for renderable
  content. Use `bind:this` or a supported attachment for the real DOM
  target. A component instance may expose a different focus API. Wait for
  the relevant DOM update with `tick()` and check the target still exists.
- **Identity.** Key lists by stable record IDs. Reset a draft when its
  owner changes. Keep it through unrelated refetches, language changes,
  and theme switches. A key based on the serialized page or entire record
  can silently discard edits.

### 4. Replace Base UI behavior with verified Lily behavior

Inspect the installed `@lilydesignsystem/svelte-headless` exports,
component sources, types, and browser behavior. Check the target element,
forwarded attributes, default state, callbacks, and cleanup. Choose a
Lily control, a composition, a native element, or a narrow adapter.
Keep a list of remaining gaps and tests that would let you remove each
adapter. Avoid importing implementation files from inside a package.

- **Triggers.** A Base UI `render` prop can combine several behaviors
  on one node. Determine whether Lily supplies the trigger or asks for
  content. Preserve one interactive target, one accessible name, and
  one activation. Keep navigation as a real link.
- **Fields.** Verify label, hint, error, and input IDs on the rendered
  elements. Check required and invalid states, reset, native form data,
  composition input, counters, and the time a draft commits. Use
  `bind:value` only when two-way updates fit the original contract.
- **Dialogs.** Match modal behavior, title, description, initial focus,
  Escape, cancellation, and return focus. Exercise Tab in both directions
  with hidden, disabled, inert, and collapsed controls. Stack a confirmation
  above a dirty form and close the underlying layer first in a separate
  test. Only the top modal should respond, and scrolling must recover.
- **Menus and tooltips.** Check arrow-key opening, focus on the intended
  item, dismissal, and positioning near viewport edges. Test the fallback
  without CSS anchors. Verify a tooltip can be hovered and dismissed
  without losing focus.
- **Composite controls.** For Splitter, measure pointer movement,
  keyboard resizing, cancellation, and persistence on commit. For
  checkboxes, switches, and grouped buttons, inspect the real checked,
  pressed, or selected semantics before styling them.

### 5. Convert one control and prove its contract

Consider a React Base UI button with `disabled={busy}` and
`focusableWhenDisabled`. While a request is pending it must retain focus
and reject repeat activation. In a Lily Svelte binding that supports
`disabledFocusable`, a nonsubmit action can look like this.

```svelte
<script lang="ts">
  import { Button } from "@lilydesignsystem/svelte-headless"

  let { busy, label, onRun }: {
    busy: boolean
    label: string
    onRun: () => void
  } = $props()
</script>

<Button type="button" disabled={busy} disabledFocusable
  aria-busy={busy}
  onmousedown={(event) => {
    if (busy) event.preventDefault()
  }}
  onclick={onRun}>
  {label}
</Button>
```

The busy mouse-down guard preserves existing focus in WebKit, where
a second click can move focus before a click handler runs. The Lily
option handles activation. Check both responsibilities in the installed
binding before removing either safeguard.

The parent passes a translated label and owns the operation. Keep the
write guarded at its entry point as well. Delay the response, press
Enter twice, then Space, then click. Expect one request, the same focused
button, and an accessible busy state. After completion, verify the next
activation works. For a submit action also test implicit submission from
an input and failure followed by retry.

### 6. Port forms and asynchronous work without losing drafts

For a single-record editor, evaluate `@lilydesignsystem/svelte-record-editor`
against the required fields and submission contract. A simple form may
only need field controls. Check the installed API for custom fields,
validation, focus, and confirm or cancel callbacks.

Create one draft per editing session. Compare the outgoing payload with
the source, including unchanged, cleared, omitted, and null values.
Distinguish cancel, save, and save-and-add-another. Reopen a canceled
form and check that changes have not leaked. A background read must not
overwrite active input.

If the source uses TanStack Query, evaluate `@tanstack/svelte-query`
separately from routing. Preserve query identity, invalidation, stale
data, retry rules, and cancellation. Assign one owner to each read.
Avoid fetching the same record independently in a route loader and a
component. Trace observer lifetime during navigation.

For authenticated applications, scope private state to the relevant
account, tenant, and record. Recheck permissions at the server. Switch
accounts while a request is in flight and verify a late result cannot
populate the new session. Test expired sessions, conflicting saves, and
a lost response after the server accepted a write. Reconcile uncertain
writes before retrying. Follow the product's approved draft recovery
policy.

### 7. Port navigation at the chosen boundary

**Standalone Svelte.** Keep the host's routing and rendering contract.
Prove mount, prop updates, cleanup, back navigation, and focus restoration.
Do not introduce a new application shell for a component-only task.

**SvelteKit.** Map each existing URL to a real page and identify the
layout that should survive navigation. Route groups can separate public
entry points from authenticated screens. The following example separates sign-in and record pages.

```text
src/routes/+layout.svelte
src/routes/+error.svelte
src/routes/(entry)/sign-in/+page.svelte
src/routes/(workspace)/+layout.svelte
src/routes/(workspace)/[space]/+page.svelte
src/routes/(workspace)/[space]/records/[id]/+page.svelte
```

Keep shared navigation in layouts and render their children. Let pages
own feature imports. Return serializable data from server loads. Avoid
selecting a page component in a root switch. Check that an anonymous
visit does not fetch private features. Use the installed router's URL
resolution and navigation APIs. Test base paths, search parameters,
fragments, old bookmarks, direct reloads, Back, Forward, and missing URLs.

Choose server rendering, prerendering, or browser rendering per route
and host capability. A static host needs an explicit plan for dynamic
deep links. Keep API paths and missing assets out of the page fallback.
For a prerendered site, test first paint without JavaScript, hydration,
and client navigation. Ensure a persistent layout does not rebuild
static placeholders on every navigation.

Keep public snapshot caches separate from private state. If public
content is cached across visits, key it by application, publication,
locale, and resource identity. Publish a changed snapshot and verify
that old tabs cannot overwrite it. Test missing content and unavailable
storage. Keep user data out of shared caches.

### 8. Preserve the visual and language contracts

Compare the source and target with the same content, viewport, theme,
and state. Inspect computed styles on real controls. CSS scoping, portal
placement, wrapper changes, and selector order can alter focus and
wrapping. Try one Lily style group at a time. Verify a new theme on
controls that still use local styles. Keep the styling system if its
replacement was outside the request.

Use one active locale for application messages, Lily labels, and
locale-dependent formatters. Preserve the initial server language.
Recreate date and number formatters when the locale changes. Keep
language packs local to the routes that need them. A failed speculative
load must leave the current language usable. Test a rapid switch,
a rejected pack, translated rich content, and all plural categories
used by each supported language.

Set a meaningful page title per route. Verify the document language,
focus target, and announcements on navigation. A filter update should
not cause a full page announcement. Test speech separately from DOM
assertions and capture which combinations were actually heard.

### 9. Measure the cost of the first interaction

Use production builds, identical fixtures and permissions, and fresh
browser contexts. Alternate source and target runs. Record browser,
viewport, network delay, bandwidth, data-saving preference, and sample
count. Separate the time to an available trigger from click to usable
input, and check the last optional control too.

- Compare cold and repeat visits, immediate keyboard activation, touch,
  and pointer activation after idle. Include a viewer who never edits.
- Sum the distinct scripts and styles actually requested per journey.
  Use the same compression method for both builds. Report initial bytes,
  additional requests on activation, and total bytes after opening.
- When a frequent edit is slow, try loading its code alongside authorized
  data reads. Compare that with loading on intent and on activation.
  Respect data-saving preferences for speculative work. Record the
  extra cost paid by people who never open a prepared feature.
- Reuse in-flight code imports, clear a rejected promise for retry, and
  keep drafts outside the module cache. Open a lightweight, dismissible
  dialog while waiting. Handle load failure locally. Block the chunk,
  retry, and close before completion. A late response must not steal
  focus from another dialog or replace the whole page.
- Turn a proven improvement into a reproducible check, such as no extra
  asset request on a prepared opening. Establish route budgets from
  measurements. Avoid brittle timing assertions on shared runners.

### 10. Verify the complete slice and retire temporary code

Run the project's type checker, lint, unit tests, and production build.
Include Svelte components and rune modules in type-aware checks. Exercise
real routes, lazy language packs, dialogs, and focus in supported browsers.
A test harness that preloads every pack or bypasses layouts can conceal
a broken direct visit.

Verify production headers, script and style policy, Trusted Types where
enforced, and route fallback behavior on the deployment target. Prefer
supported framework options. If an internal build transform is necessary,
test both a changed match and a missing input file, fail the build on an
unexpected shape, and document when to remove it.

Check shared package changes trigger every affected application's CI.
Remove obsolete React providers, adapters, styles, imports, tests, and
dependencies only when the migrated journeys cover their behavior.
Preserve unrelated consumers in a shared workspace. Test rollback with
old links and an in-progress session before proposing a switch.

## Output format

For an implementation, deliver working code, regression tests, and a
short report. For a plan, give the migration order, proof for each slice,
and rollback points. For a review, sort findings by impact and cite
source and target locations.

```text
Scope, revisions, and versions
Journey and expected behavior
React owner and Base UI parts
Svelte owner and Lily controls or adapters
Preserved behavior, deliberate changes, and remaining gaps
Before and after measurements with test conditions
Checks run, checks still needed, and rollback path
```

## Ground rules

- Preserve public URLs, accessibility, data formats, and user work.
- Separate requested changes from optional redesigns and backend changes.
- Verify APIs in the installed binding. Treat proposed controls as proposals.
- Report a simulator, a local build, and a hosted check separately.
- Avoid attributing whole-application results to a compiler alone.

## Self-check before answering

- Can the same keyboard journey run on both builds and submit the same data?
- Which changes reset the draft, and which must preserve it?
- Does navigation retain the right layout and clear private state on identity change?
- Can the user recover after a failed import, language switch, or save?
- Were the first usable field and the last optional control both measured?
- Which differences and unverified release risks remain?

## Common pitfalls

- Translating every React effect into a Svelte effect that duplicates state.
- Replacing a composed trigger with nested buttons or losing its focus ref.
- Preserving a stale session in a shared service or a rejected import in a cache.
- Loading every route in a root layout or remounting the shell on every page.
- Moving latency to a later control and calling the whole form faster.
- Treating passing simulated tests as proof of hosted authentication or speech.

## Example prompt

> Port a React and Base UI directory editor to Svelte and Lily. Preserve
> the existing API, language switching, keyboard navigation, and appearance.
> Keep the draft when a session warning opens. Test a failed save, direct
> reload, and a read-only visit. Compare the first editable field and
> initial download on production builds before recommending rollout.

## Learn more

- [[web-framework-from-react-into-svelte]] covers the general conversion.
- [[lily-design-system-svelte]] covers Lily's Svelte packages.
- [Base UI composition](https://base-ui.com/react/handbook/composition) explains how source triggers share elements.
- [Svelte 5 migration guide](https://svelte.dev/docs/svelte/v5-migration-guide) and [SvelteKit routing](https://svelte.dev/docs/kit/routing) cover the target programming model.
- [Lily Design System](https://lilydesignsystem.com/) and [TanStack Svelte Query](https://tanstack.com/query/latest/docs/framework/svelte/overview) provide component and data library references.
- [[playwright-testing-with-typescript]], [[screen-reader-testing]], [[localization-testing]], and [[performance-testing]] cover verification.
