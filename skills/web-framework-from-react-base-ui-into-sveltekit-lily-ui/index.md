---
name: web-framework-from-react-base-ui-into-sveltekit-lily-ui
description: Use when migrating, resuming, or reviewing a React application with Base UI in SvelteKit with Lily UI, including file-based routes, rendering, runes, forms, caches, preloading, and deployment. Use [[web-framework-from-react-into-svelte]] for a component conversion and [[lily-design-system-svelte]] for choosing Lily controls in an existing Svelte application.
---

# Web Framework from React + Base UI into SvelteKit + Lily UI

Port one complete journey at a time. Start at a bookmarked URL, follow
the user through a decision, and check the result after a fresh visit.
SvelteKit may run the first visit on a server, reuse the same component
for a different record, or start loading a destination before the user
opens it. Each changes the lifetime of state that once belonged to a
React tree.

Use this skill for a SvelteKit target. The examples use Svelte 5 runes
and SvelteKit 3 with TypeScript. Inspect the installed versions, generated
route types, adapter, and Lily exports before copying an API. Retain the
repository's language and conventions where they fit.

## Input required

- React baseline, target branch, local changes, lockfiles, build scripts,
  supported browsers, deployment target, and contribution rules.
- Route definitions, redirects, layouts, data loaders, providers, query
  keys, API contracts, permissions, and existing browser tests.
- Base UI imports and wrappers, theme or token sources, languages,
  accessibility expectations, and examples of important visual states.
- The release boundary, acceptable differences, performance budgets,
  draft recovery policy, and way back to the source build.

## Questions to ask first

Answer these from the repository and supplied material. Ask the user
only for consequential gaps, together.

1. Which journeys and external links must keep working through rollout?
2. Which pages need request-time rendering, static publication, or a browser-only shell?
3. Which reads can be shared, and what event makes each copy obsolete?
4. What survives navigation, reload, sign-out, a scope change, or a failed save?
5. Which changes to appearance, dependencies, hosting, and server behavior are authorised?

## Method

### 1. Capture the source behavior and the state of the port

Find the common starting revision. Inspect changes on both sides since
then, including fixes that landed on the source while the port was in
progress. Inspect staged, unstaged, and untracked work. Preserve unrelated
edits. Use the project's own dependency manager and isolated outputs for
the two builds.

Trace one journey through its router, layouts, data access, state,
controls, and final side effect. Search copied components as well as
direct dependencies.

```sh
rg -n '@base-ui/|@base-ui-components/|mergeProps|useRender|createPortal'
rg -n 'createBrowserRouter|createFileRoute|useNavigate|useSearchParams|loader|redirect'
rg -n 'useQuery|queryKey|invalidateQueries|useSyncExternalStore|createContext'
rg -n 'useEffect|useLayoutEffect|onOpenChange|onValueChange|focusableWhenDisabled'
```

Record a source test that can run against both products. Capture the
initial address, meaningful HTML, title, focus, role and name of each
control, payload, response, visible outcome, and behavior on Back and
reload. Include slow, denied, empty, and error responses. Mark known
source failures separately.

For a partial port, label each route as still served by React, running
in Kit with a bridge, or verified in Kit. Give a bridge an owner and
a removal test. During coexistence, choose one router for each URL and
one renderer for each DOM subtree. Use a full document navigation at an
application boundary if necessary.

### 2. Design routes from addresses and lifetimes

Write a route table before moving files. Include host base path, old
bookmarks, dynamic segments, search parameters, fragments, redirects,
access checks, response status, and which state should survive. Consider a catalogue with the following addresses.

| Public address | Kit route below `src/routes` | What belongs there |
| --- | --- | --- |
| `/sign-in` | `(entry)/sign-in/+page.svelte` | Anonymous entry and sign-in errors |
| `/entries` | `(browse)/entries/+page.svelte` | Search, filters, and visible results |
| `/entries/a` | `(browse)/entries/[id]/+page.svelte` | One entry and its local interaction |
| `/teams/red` | `(private)/teams/[team]/+page.svelte` | Authorised team overview |
| `/teams/red/entries/a` | `(private)/teams/[team]/entries/[id]/+page.svelte` | Team-specific record and edit permission |

Groups in parentheses organise layouts without adding URL segments.
Keep static siblings such as `new` distinct from dynamic IDs. Account
for optional segments, catch-alls, case, encoding, trailing slashes,
reserved page names, and old query strings. Avoid two groups producing
the same public path.

Give the root layout global styles, the smallest shared context, and
the parts that should stay mounted on every visit. Put private navigation
and expensive providers in `(private)/+layout.svelte`. A Svelte 5
layout can forward its children with a snippet.

```svelte
<script lang="ts">
  import type { LayoutProps } from "./$types"
  let { children }: LayoutProps = $props()
</script>

<main>{@render children()}</main>
```

Choose one owner for the main landmark. Let actual `+page.svelte` files
import the features they display. Returning constructors from loads or
switching over route IDs in a root component can pull every feature into
the first visit. Confirm the result in the network trace. Check the
shared shell mounts once across sibling navigation and resets at the
intended group boundary.

Place `+error.svelte` at an ancestor that survives the relevant failure.
Include a useful title, a safe explanation, and a working next step.
Exercise both page-load and layout-load failures. A failed layout needs
an error boundary above it. Provide a fallback for root failures.

### 3. Choose rendering and data access together

| Requirement | Starting point | Evidence to collect |
| --- | --- | --- |
| Public content known at release | Prerender pages and enumerate dynamic entries | Published addresses, language variants, real 404s, and readable HTML without scripting |
| Personalised first response | Server rendering with request-scoped identity | Two simultaneous users receive only their own data |
| Browser application on a static host | Deliberate client rendering, a supported adapter, and explicit host fallbacks | Reload a deep link, a missing asset, and an API address separately |

Use `+page.server.ts` or `+layout.server.ts` for server-only reads, credentials,
and request-local identity. Return only safe, serializable fields. A
server load can run during prerendering, so keep private content outside
the prerendered tree. A static host cannot run a request-time action.

Use `+page.ts` or `+layout.ts` for universal work safe in every environment
where the route runs. Use the supplied `fetch` for route reads. Check
the first server response and hydration for duplicate requests. Keep
browser globals in browser-only execution paths. A library that touches
`window` during import may need a client-only dynamic import.

Read the specific `params` and `url.searchParams` that control a load.
Use `depends` to declare additional invalidation targets. Keep loads
safe to repeat or abandon, including when a user merely hovers. Never
save, redeem a one-time link, or send a business event from a speculative
load. Start independent reads together. Await `parent()` when the child
needs its result, and measure any resulting waterfall.

A layout access check improves navigation. Enforce authorisation again
on each protected read and write, including direct requests. Child loads
can start concurrently, and an existing layout can survive navigation.
Keep user-specific service instances and query clients out of shared
server module state.

### 4. Convert React state into Svelte 5 ownership

| Source responsibility | Svelte approach | Check |
| --- | --- | --- |
| Props, children, render callbacks | Typed `$props()`, snippets, and `{@render}` | Required props, fallback content, and the actual interactive element |
| Local state and reducers | `$state` plus pure transition functions | Initial value, reset event, and independent instances |
| Render-time computation | `$derived` or `$derived.by` | Changing a prop, route parameter, or language updates the output |
| Effects and layout effects | Event handlers, `onMount`, `$effect`, or `$effect.pre` according to cause | Setup count, DOM timing, and teardown |
| Refs and portals | `bind:this`, a supported attachment, or the control's focus API | Mount, focus return, and removal |
| Providers and subscriptions | Context holding a per-owner instance, reactive getters, or `createSubscriber` | Remount, identity change, and cleanup |

Read changing `page` properties from `$app/state` in reactive expressions.
For example, `const term = $derived(page.url.searchParams.get("q") ?? "")`
tracks the current address. A one-time destructure of a nested value
can leave a reused page showing the previous record.

Keep derived calculations free of writes and subscriptions. Use
`.svelte.ts` or `.svelte.js` for reusable rune logic. Create a typed
`createContext` pair once when supported, then supply a fresh instance
from the owning component. Pass a getter for a replaceable value.
Adapt external sources once per owner, start listening on demand, and
return the unsubscribe function. Do not allocate a query observer or
subscriber inside a derived expression.

Use `$effect` for synchronising with external systems in the browser.
Read dependencies before asynchronous work, return cleanup synchronously,
and abort or ignore stale results. Use `tick()` when focus depends on a
DOM update. Effects cannot supply content needed in the initial server
HTML. Remove memoization only after checking whether a consumer depends
on stable callback identity.

Key rows by stable IDs. Use a narrow `{#key}` where the lifetime actually
ends. A team, user, and entry can each change independently. If the
product preserves work across those transitions, keep authorised drafts
in a separate owner and restore them explicitly. Never key the whole
application by a serialized response.

### 5. Prove route reuse, invalidation, and a Lily control together

Try this small public catalogue in a server-capable Kit starter. It
contains two names, a local scratch field, and a reset button. Refreshing
the same entry must keep typed text, including an intentionally empty
string. Moving to another entry deliberately resets the field. No write
is implied. Place the following three files together in
`src/routes/(browse)/entries/[id]/`.

**`+page.server.ts`** declares the dependency and the missing-entry outcome.

```ts
import { error } from "@sveltejs/kit"
import type { PageServerLoad } from "./$types"

const names = new Map([["a", "Apricot"], ["b", "Berry"]])

export const load = (({ params, depends }) => {
  const id = params.id
  depends(`catalog:entry/${id}`)
  const name = names.get(id)
  if (!name) error(404, "Entry not found")
  return { id, name }
}) satisfies PageServerLoad
```

**`+page.svelte`** uses the generated route type and resolves the grouped
route ID to a public address.

```svelte
<script lang="ts">
  import { resolve } from "$app/paths"
  import { invalidate } from "$app/navigation"
  import type { PageProps } from "./$types"
  import Draft from "./Draft.svelte"

  let { data }: PageProps = $props()
  const other = $derived(data.id === "a" ? "b" : "a")
</script>

<svelte:head><title>{data.name} | Catalogue</title></svelte:head>
<h1>{data.name}</h1>
<a href={resolve("/(browse)/entries/[id]", { id: other })}>Other entry</a>
<button onclick={() => invalidate(`catalog:entry/${data.id}`)}>Refresh</button>
{#key data.id}
  <Draft name={data.name} />
{/key}
```

**`Draft.svelte`** lets the latest saved name flow through until the
first local edit. The Lily action explicitly stays outside form submission.

```svelte
<script lang="ts">
  import { Button } from "@lilydesignsystem/svelte-headless"

  let { name }: { name: string } = $props()
  let edit = $state<string | undefined>(undefined)
  const value = $derived(edit ?? name)
</script>

<label>
  Try a name
  <input {value} oninput={(event) => (edit = event.currentTarget.value)} />
</label>
<Button type="button" onclick={() => (edit = undefined)}>
  Use current name
</Button>
```

Open `/entries/a` directly and inspect the initial HTML. Type a different
value, activate Refresh, and confirm a new load occurred while the field
kept the edit. Press Enter on Use current name. Clear the field, follow
Other entry, and check the heading, title, and input all say Berry.
Go Back, reload, and visit `/entries/missing` directly. Expect Apricot
on return and an HTTP 404 for the unknown entry.

This example uses simple, bounded IDs. In a private feature, include the
security scope in dependency keys and state lifetimes. Handle failed
refreshes visibly. Add dirty-form protection or draft restoration before
using a reset-on-navigation policy for valuable input.

### 6. Separate route freshness from stored data

A React query cache can provide request sharing, stale reads, retries,
and background updates. Kit load dependencies describe when a route
needs fresh data. Preserve the behaviors the product actually uses.
Make a small table like this for each migrated read.

| Owner | Identity and lifetime | Refresh or eviction |
| --- | --- | --- |
| Kit load | Matched route and tracked inputs | Navigation that changes an input, or targeted `invalidate` |
| Query client, if present | Account, scope, resource, and result-changing options | Mutation, policy-driven refetch, account change, or disposal |
| Form owner | Author, scope, record, and editing session | Explicit save, discard, or approved recovery rule |
| Code import | Component module within the running application | Clear a failed attempt, recover from an obsolete build |
| HTTP cache | Request URL, method, and relevant variation headers | Published freshness and revalidation policy |
| Optional persistent public cache | Application, publication revision, locale, and resource | New publication, withdrawal, corruption, or eviction |

**Kit-owned read.** Declare a dependency in the load that uses it.
After a confirmed write, invalidate the affected detail, list, and
counts as needed. Changing the URL can handle a filter that the load
already tracks. Use broad invalidation only when the set of affected
reads warrants it. Invalidating a route alone cannot evict a query
client's data or a persistent browser copy.

**Query-owned read.** When using TanStack Query, port query options,
keys, stale times, cancellation, optimistic changes, retry policy, and
error handling to the installed Svelte binding. Reuse the same options
and client for any load-time preparation and the consuming component.
Respect the binding's reactive access pattern. Check observer count
after repeated navigation. Verify one underlying read for two consumers
of the same fresh result. Keep the choice of query library independent
of the router.

**Private data.** Initialise one client per request for server work or
per authorised browser lifetime. On identity or scope changes, cancel
outstanding work, detach observers, and remove private entries according
to policy. Ignore late responses from an earlier owner. Test two accounts
with the same record ID. Check that shared HTTP caches and service
workers cannot replay personalised results to another user.

**Public, versioned data.** Use persistent storage only for content
approved for reuse. Use the following procedure for public releases.

1. Give each release a revision that changes when its content changes,
   including removal. A code version alone can miss content-only releases.
2. Namespace data by application and base path, compatible format,
   content revision, language, and resource. Include every request option
   that changes the result. Keep purely visual preferences separate.
3. Accept only successful responses of the expected type, revision, and
   identity. Reject redirects to sign-in, HTML fallback pages, private or
   non-storable responses, and malformed payloads. Revalidate or request
   a versioned address when filling a new namespace.
4. Detect publication changes through a trustworthy freshness check.
   Switch document, in-memory indexes, and stored data coherently.
   An old tab returning from history must never delete a newer revision.
   Avoid ordering opaque hashes as though they were sequence numbers.
5. Exercise new content, changed content, withdrawal, two tabs on
   different releases, missing storage, and quota failure. Fall back to
   an ordinary read when storage fails. Never revive a withdrawn item
   from an older collection after a confirmed removal.

Document the allowed stale interval and what happens offline. Keep
sensitive data and unreleased drafts out of reusable public content.

### 7. Port links, navigation, and preloading

Prefer ordinary anchors with `resolve` from `$app/paths` for internal
destinations. Preserve open-in-new-tab, modifier keys, copied links,
history, and focus. For imperative moves, await `goto` on the resolved
destination. Verify the version's options for replacing history, scroll,
and focus. Use Kit's history helpers for shallow state when the URL
change should preserve the loaded page. Test the equivalent address
opened directly.

Keep shareable filters in the URL. Read actual search parameters while
preserving unrelated values and the intended fragment. Use a navigation
guard for dirty work where policy requires it. Test internal navigation,
history traversal, a document exit, and a canceled transition. A guard
cannot guarantee recovery after a tab closes.

Measure what is missing at activation before adding preloads.

- **Route code.** On Kit 3, `preloadCode` accepts a generated route ID.
  Use it for likely journeys that need code without a data read.
- **Route data.** `preloadData` accepts a destination href and can run
  loads. Resolve the actual link, including result-changing parameters.
  Distinguish a prepared next navigation from a durable multi-entry cache.
  Do not construct internal Kit data filenames or invalidation flags.
- **Product data.** For a small public collection where users often open
  several entries, compare including detail in the first response with
  fetching each detail separately. A direct detail visit should still
  be able to fetch just that entry. Test a much larger collection before
  adopting an eager strategy.
- **Feature code.** For frequent, permitted actions, compare preparing
  code alongside an existing authorised read against idle, hover, focus,
  touch, and activation-only strategies. Recheck permission when acting.
  Do not fetch an editing-only bundle for someone who cannot edit.

Treat data-saving preferences and constrained-network hints as reasons
to skip speculative transfers. Check built-in link preload attributes
as well as custom handlers. Always honour a committed click, keyboard
activation, or touch. Measure the initial bytes of eager data separately
even when speculation is off.

If warming visible links, observe newly added links and unobserve each
completed target. Disconnect on teardown. Test a short viewport with
the first card below the fold, scrolling to a second batch, and a filter
that changes a link after it has been warmed.

### 8. Translate Base UI parts into Lily interactions

Inventory the rendered element, owner of open or selected state,
callbacks, focus target, role, accessible name, dismissal rules, and
CSS selectors for every source wrapper. Inspect the installed Lily
Svelte package exports, prop types, markup, and keyboard behavior.
Map to a verified control, composition, native element, or narrow
adapter. Record the missing capability and a test for removing an adapter.

| Base UI behavior to preserve | What to inspect in Lily | Regression to test for |
| --- | --- | --- |
| Trigger composed with `render` and merged props | Who renders the button or link, and where attributes land | Nested buttons, two activations, or missing keyboard focus |
| Controlled selection | Value type, change payload, and binding support | Treating a value as an event or committing twice |
| Field with help and errors | Actual label, input, description, counter, and error relationships | Wrong name after translation or repeated field IDs |
| Focusable disabled action | Native disabled behavior, focusability, and activation guards | Double submit, implicit submit, or pointer focus loss while busy |
| Modal and nested confirmation | Initial focus, Tab order, Escape, inert background, and focus return | Both layers dismiss or scrolling stays locked |
| Menu, popover, and tooltip | Trigger ownership, positioning, hover persistence, and keyboard dismissal | Popup at the viewport origin or tooltip that cannot be dismissed |
| Resize handle or splitter | Bounds, direction, keyboard steps, cancellation, and commit event | Lost size after navigation or writes during every pointer move |

Use the Lily field or record editor only if it can preserve the source's
draft, validation, commit, cancel, custom input, and focus contracts.
Keep native form names, button types, default values, and expected
submission behavior. Avoid introducing a nested form. Verify IME input,
a cleared optional field, and a failed submit followed by a correction.

Use a supported theme and shared tokens for repeated control states.
Keep product layout and application-specific meaning local. Compare
computed focus, contrast, spacing, wrapping, and hit areas. Inspect
portalled content outside scoped styles. Remove selectors that assumed
Base UI attributes only after testing their replacement. Check forced
colors, reduced motion, zoom, long translations, and narrow screens.

### 9. Preserve writes and survive asynchronous failures

Keep the existing backend contract unless a change is requested. With
a server-capable deployment, evaluate `+page.server.ts` actions and
progressive enhancement for ordinary POST forms. Test native and
enhanced submissions. For an existing API client, keep one submit owner
and compare payloads, including missing versus empty fields. Enforce
permissions and validation on the server.

Prevent duplicate writes at the operation boundary. Show pending,
failure, conflict, and success states. Refresh server data without
overwriting an active draft. Keep original and edited values available
for conflict review. After a lost response, establish whether the write
succeeded before repeating it. Test expiry while editing, permission
loss while saving, and reauthentication as a different person.

For optional editors and dialogs, keep a lightweight shell available.
Open it immediately with an accessible title, a loading message, and
a working close action. Reuse the same import for preparation and
activation. A helper for code-only imports can be as small as this.

```ts
function shareImport<T>(start: () => Promise<T>) {
  let pending: Promise<T> | undefined
  return () => {
    pending ??= start().catch((error: unknown) => {
      pending = undefined
      throw error
    })
    return pending
  }
}
```

Create the helper once per component module. Call it with a literal
dynamic import so the bundler can analyse it. Share the module promise
only. Store a fresh draft, current permissions, and active dialog state
with the caller. Handle both speculative and explicit rejections. Use
`{:catch}` in the dialog body with Retry and Close. Test closing during
loading and opening something else. A late response must leave the new
focus target alone.

Clearing a rejected promise lets the application try again. A browser
can still remember a failed module, or the deployed build can have
removed the old asset. Offer a safe update path that protects user
work. Distinguish a missing chunk from an exception in module code.

Use `<svelte:boundary>` for recoverable rendering errors near the feature.
Report failures without exposing private input, offer a reset, and let a
new route recover independently. Catch event-handler and background
promise failures where they start. Keep session recovery and valuable
drafts outside the subtree a feature error can replace.

### 10. Keep language, focus, and announcements coherent

Use one locale decision for the initial HTML, application messages,
Lily labels, and date and number formatting. Respect a language in
the URL when it is the source of truth. With request-time preferences,
ensure one visitor's choice cannot leak into another visitor's response.
For static output, generate the intended variants.

Derive formatters from the live locale. Pass supported labels from the
matching Lily language pack. Keep application copy separate from
component labels. Verify the actual exports before using a pack helper.
Prepare the next route's messages alongside its data when independent.
Commit the active language and required scopes only after preparation
succeeds and the selection is still current.

Test missing entries, failed navigation followed by language switching,
rapid switching, sign-out, translated rich content, and every plural
category the supported languages use. A missing page must have all the
messages it reads. Avoid loading every language in a test harness.

Give each destination a meaningful localized `<title>`. Check how Kit's
route announcer interacts with heading focus and local status messages.
A change of filter should leave a usable focus target. Assess actual
speech with supported assistive technology. Keep those results distinct
from accessibility tree assertions.

### 11. Test the production build on its intended host

Run generated type synchronization, Svelte diagnostics, type-aware lint
on components and rune modules, unit tests, and the actual release build.
Check generated route types in the target project. A scratch application
needs its own generated types even when dependencies are shared.

Exercise a direct request before any in-app click. If a successful
build returns a 500 and the server reports an unknown `.svelte` extension
inside a Lily package, inspect how the server build externalised it.
Check package exports and plugin configuration. When the dependency
needs Vite compilation, try adding only the affected package to the
existing `ssr.noExternal` list, for example
`ssr: { noExternal: ["@lilydesignsystem/svelte-headless"] }`. Rebuild
and repeat the direct request. Keep existing entries. Remove the
workaround when the installed package and build handle it unaided.

Test rendered responses behind the intended adapter and host.

- Verify status, redirect, base path, language, and meaningful content
  for a deep link, unknown ID, unpublished entry, and expired session.
- Check that missing scripts, styles, and API requests retain their
  expected response types and errors. Avoid a blanket HTML fallback.
- Check the production content policy, including inline scripts and
  styles, and Trusted Types where enforced. Exercise both an allowed
  control and a prohibited operation in a test environment.
- Verify compression, variation by accepted encoding, and freshness.
  Reserve immutable caching for content-addressed assets. Revalidate
  mutable HTML, release markers, and publication manifests.
- Prefer supported configuration. For a necessary build transform,
  fail when its intended input disappears or changes shape. Test the
  final output, an unmatched input, and a build that never visits it.

### 12. Compare, release, and remove the bridge

Keep the real layouts and route loads in at least one browser suite.
Verify keyboard, pointer, and touch journeys in the supported engines.
Include a nested dialog, a failed dynamic import, a session change, an
old bookmark, a rapid Back action, and a language switch. Test controls
before and after hydration. Wait for observable readiness instead of
using an arbitrary sleep.

Run equivalent production builds with the same data, user rights,
language, viewport, network, and compression. Alternate the builds,
record sample counts and variation, and report at least these cases.

| Case | Measure |
| --- | --- |
| Cold direct visit | HTML, scripts, CSS, data, request chain, layout movement, and usable controls |
| Immediate activation | Key or touch to destination heading, first usable input, and last required control |
| Prepared activation | Bytes spent before the click, extra requests, and remaining delay |
| Repeat visit or new publication | Reuse, revalidation, and time until corrected or withdrawn content takes effect |
| Read-only or data-saving visit | Avoidable features fetched and time to the requested content |

Use a trace to separate network wait, intentional scheduling, JavaScript,
layout, and paint. Compare whole journeys. A faster dialog shell can
hide a slower first field. Prefer stable regression checks such as one
write per activation, no editing bundle on an anonymous visit, or no
extra request for an already available detail. Choose numeric budgets
from measured requirements.

Check that shared package edits trigger tests in every consuming app.
Retire obsolete React providers, Base UI adapters, router shims,
styles, and dependencies only when remaining consumers and rollback
are accounted for. Rehearse the switch back with old links and a
partly completed task. Report remaining differences explicitly.

## Output format

Deliver the requested code or plan, the tests, and a concise handover.
For a review, put the highest-impact gaps first with reproduction steps
and source locations.

```text
Baseline, target, versions, and scope
URL → route file → rendering mode → permission check → surviving layout
React owner → rune or load owner → reset event → recovery behavior
Read → cache identity → freshness rule → invalidation → isolation test
Base UI behavior → Lily control or adapter → keyboard and focus evidence
Production comparison, test conditions, and observed differences
Checks passed, checks blocked, release decision, and rollback path
```

## Ground rules

- Preserve user work, public addresses, data contracts, and accessibility.
- Confirm the behavior of installed packages and generated types.
- Keep optional architecture, visual, and backend changes separate.
- Distinguish a local production preview from a verified hosted deployment.
- Keep speculative loads safe to repeat, cancel, and abandon.

## Self-check before answering

- Can someone reach every migrated page directly and return with Back?
- Which values survive a refresh, a parameter change, and an account switch?
- Can an old tab, a private cache, or a late response show the wrong record?
- Can a user recover from a missing module, changed permission, or uncertain write?
- Does each interaction have one owner, one accessible target, and one effect?
- Which results were measured, and what remains unverified?

## Common pitfalls

- Treating a successful client transition as proof of server rendering.
- Importing all pages into a root layout or rebuilding the shell at every leaf.
- Copying route props into local state once and ignoring later updates.
- Confusing Kit invalidation, query freshness, and browser cache eviction.
- Clearing a user's draft by keying on every refetch.
- Testing a fully prepared pointer click while missing the first keyboard or touch action.
- Removing a source wrapper without preserving its keyboard and focus behavior.

## Example prompt

> Migrate a React and Base UI catalogue to SvelteKit and Lily UI.
> Preserve bookmarked filters, team-specific permissions, and the existing
> write API. Prerender the public entries, keep private edits recoverable,
> and demonstrate what changes after a new release. Verify an immediate
> keyboard opening, an interrupted save, and a direct visit in each
> supported browser. Report the route and cache decisions and the rollback
> procedure.

## Learn more

- [[web-framework-from-react-into-svelte]] covers the underlying component conversion.
- [[lily-design-system-svelte]] covers package selection and component discovery.
- [Base UI composition](https://base-ui.com/react/handbook/composition) and [Lily Design System](https://lilydesignsystem.com/) help compare interaction contracts.
- [SvelteKit routing](https://svelte.dev/docs/kit/routing), [page options](https://svelte.dev/docs/kit/page-options), and [form actions](https://svelte.dev/docs/kit/form-actions) cover route design.
- [Loading data](https://svelte.dev/docs/kit/load), [state management](https://svelte.dev/docs/kit/state-management), and [navigation](https://svelte.dev/docs/kit/$app-navigation) cover ownership and invalidation.
- [Link options](https://svelte.dev/docs/kit/link-options) and [paths](https://svelte.dev/docs/kit/$app-paths) cover speculative loads and resolved addresses.
- [Svelte runes](https://svelte.dev/docs/svelte/what-are-runes) and [reactive utilities](https://svelte.dev/docs/svelte/svelte-reactivity) cover derivation and subscriptions.
- [Vite SSR options](https://vite.dev/config/ssr-options) cover server dependency compilation.
- [[playwright-testing-with-typescript]], [[screen-reader-testing]], and [[performance-testing]] cover verification.
