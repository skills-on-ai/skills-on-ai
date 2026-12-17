<script lang="ts">
	import { page } from '$app/state';
	import { ContainerWithFixedWidth, Badge } from '@lilydesignsystem/svelte-headless';
	import Seo from '#lib/components/site/Seo.svelte';
	import { skills } from '#lib/data/skills.js';
	import { categories } from '#lib/data/categories.js';
	import { SITE_DESCRIPTION } from '#lib/site.js';

	let query = $state('');

	// The header's search picker navigates to /?<terms>; load those terms
	// into the filter, both on arrival and on later navigations.
	$effect(() => {
		const raw = page.url.search.slice(1);
		if (raw && !raw.includes('=')) query = decodeURIComponent(raw.replace(/\+/g, ' '));
	});

	const skillsByCategory = new Map(
		categories.map((cat) => [cat.slug, skills.filter((s) => s.category === cat.title)])
	);

	// Match each search term against the slug, title, and description, treating
	// hyphens, underscores, and spaces alike, so a pasted slug such as
	// "web-framework-from-react-into-svelte" finds its skill.
	const normalize = (text: string) => text.toLowerCase().replace(/[-_\s]+/g, ' ').trim();

	const haystacks = new Map(
		skills.map((s) => [s.slug, normalize(`${s.slug} ${s.title} ${s.description}`)])
	);

	const terms = $derived(normalize(query).split(' ').filter(Boolean));

	const searching = $derived(terms.length > 0);

	const filtered = $derived(
		searching
			? categories
					.map((cat) => ({
						...cat,
						skills: (skillsByCategory.get(cat.slug) ?? []).filter((s) => {
							const haystack = haystacks.get(s.slug) ?? '';
							return terms.every((term) => haystack.includes(term));
						})
					}))
					.filter((cat) => cat.skills.length > 0)
			: categories.map((cat) => ({ ...cat, skills: skillsByCategory.get(cat.slug) ?? [] }))
	);
</script>

<Seo title="Skills on AI" description={SITE_DESCRIPTION} path="/" />

<main id="content">
	<ContainerWithFixedWidth maxWidth="72rem">
		<section class="hero">
			<h1>Skills on AI</h1>
			<p class="subheadline">Do more faster with your AI</p>
			<p class="lede">
				A catalog of AI coding skills — reference material an AI agent loads on demand for
				testing frameworks, cloud platforms, databases, design systems, programming languages,
				and more. Each skill is a single <code>SKILL.md</code> file with trigger conditions and
				grounded content.
			</p>
		</section>

		<label class="search-label" for="skill-search">Filter skills</label>
		<input
			id="skill-search"
			type="search"
			placeholder="Search by name or description…"
			bind:value={query}
		/>

		{#each filtered as category (category.slug)}
			<details class="category" open={searching}>
				<summary>
					<span class="category-title">{category.title}</span>
					<Badge label="{category.skills.length} skills">{category.skills.length}</Badge>
				</summary>
				<ul class="skill-list">
					{#each category.skills as skill (skill.slug)}
						<li>
							<a href="/skills/{skill.slug}/">{skill.title}</a>
							<span class="skill-description">— {skill.description}</span>
						</li>
					{/each}
				</ul>
			</details>
		{/each}

		{#if filtered.length === 0}
			<p>No skills match "{query}".</p>
		{/if}
	</ContainerWithFixedWidth>
</main>

<style>
	.hero {
		padding-block: 1.5rem 2rem;
		background: none;
		text-align: center;
		color: #111827;
	}
	.hero h1 {
		font-size: 3.25rem;
		line-height: 1.1;
		margin-block: 0 0.5rem;
		color: inherit;
	}
	.subheadline {
		font-size: 1.5rem;
		font-weight: 600;
		line-height: 1.3;
		margin-block: 0 1rem;
		color: inherit;
	}
	.lede {
		max-width: 60ch;
		font-size: 1.15rem;
		margin-inline: auto;
		color: inherit;
	}
	.search-label {
		display: block;
		font-weight: 600;
		margin-bottom: 0.35rem;
	}
	input[type='search'] {
		width: 100%;
		max-width: 32rem;
		padding: 0.6rem 0.8rem;
		font-size: 1rem;
		border: 1px solid var(--color-border, #d0d5dd);
		border-radius: 0.4rem;
		margin-bottom: 2rem;
	}
	.category {
		margin-bottom: 0.75rem;
		border: 1px solid var(--color-border, #d0d5dd);
		border-radius: 0.5rem;
		padding: 0 1rem;
	}
	.category summary {
		cursor: pointer;
		list-style: none;
		display: flex;
		align-items: center;
		gap: 0.6rem;
		padding-block: 0.9rem;
		font-size: 1.15rem;
		font-weight: 600;
	}
	.category summary::-webkit-details-marker {
		display: none;
	}
	.category summary::before {
		content: '▶';
		display: inline-block;
		font-size: 0.7em;
		transition: transform 0.15s ease;
	}
	.category[open] summary::before {
		transform: rotate(90deg);
	}
	.category-title {
		flex: 1;
	}
	.skill-list {
		list-style: none;
		margin: 0;
		padding: 0 0 1rem;
	}
	.skill-list li {
		padding-block: 0.4rem;
		border-top: 1px solid var(--color-border, #eef1f5);
	}
	.skill-list li:first-child {
		border-top: none;
	}
	.skill-description {
		font-size: 0.9rem;
		opacity: 0.8;
	}
</style>
