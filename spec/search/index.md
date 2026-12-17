# Search

**Summary.** The home page filters the catalog as the visitor types, and a
skill matches when every search term appears in its slug, title, or
description.

## Scope

Covers how site search reads its terms and decides which skills match. The
site's stack and header controls are in [site](../site/index.md); the skill
data it searches is generated as described in [catalog](../catalog/index.md).

## Principles and rules

- **Entry points:** the home page filter input, and the header search picker,
  which navigates to `/?<terms>`. The home page reads those terms into its
  filter on arrival and on later navigations. A query string containing `=`
  is not treated as search terms.
- **Fields searched:** each skill's slug, title, and description. The skill
  body is not searched.
- **Normalizing:** lowercase the query and the fields, and treat runs of
  hyphens, underscores, and whitespace as one space. A pasted skill name such
  as `web-framework-from-react-base-ui-into-sveltekit-lily` therefore matches
  its skill, whose title is spelled with spaces.
- **Matching:** split the normalized query into terms. A skill matches when
  every term is a substring of its normalized slug, title, and description
  together, so `base ui sveltekit` matches without the words being adjacent
  or in order.
- **Results:** show only categories that contain a match, each opened. With
  no matches, show `No skills match "<query>".` An empty query shows the whole
  catalog, grouped by category and collapsed.
- **Every skill is searchable:** a skill whose category is missing from the
  generated categories cannot appear in results, so
  `bin/generate-skills-data` must report no `UNCATEGORIZED` lines.

## Detail sections

### Checking a change

After changing search, confirm that a full slug, a few words from a title, and
a word found only in a description each find the expected skill, and that an
unrelated word finds nothing. Then run `pnpm run check` and
`pnpm run build` as described in [site](../site/index.md).

## Related topics

- [site](../site/index.md)
- [catalog](../catalog/index.md)

## Sources

- [skills-on-ai.github.io/src/routes/+page.svelte](../../skills-on-ai.github.io/src/routes/+page.svelte)
- [skills-on-ai.github.io/src/lib/components/site/Header.svelte](../../skills-on-ai.github.io/src/lib/components/site/Header.svelte)
