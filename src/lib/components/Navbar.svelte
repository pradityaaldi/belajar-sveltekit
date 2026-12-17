<script lang="ts">
	import { page } from '$app/state';

	const links = [
		{ href: '/', label: 'Home' },
		{ href: '/about', label: 'About' },
		{ href: '/article', label: 'Article' },
		{ href: '/contact', label: 'Contact' }
	];
</script>

<header class="border-b border-slate-200 bg-white">
	<nav class="mx-auto flex max-w-3xl flex-wrap items-center justify-between gap-4 px-4 py-4">
		<a href="/" class="text-lg font-semibold text-slate-900">Belajar SvelteKit</a>

		<ul class="flex flex-wrap gap-1 text-sm">
			{#each links as link (link.href)}
				{@const active = page.url.pathname === link.href}
				<li>
					<a
						href={link.href}
						aria-current={active ? 'page' : undefined}
						class="rounded-md px-3 py-1.5 transition-colors {active
							? 'bg-slate-900 text-white'
							: 'text-slate-600 hover:bg-slate-100 hover:text-slate-900'}"
					>
						{link.label}
					</a>
				</li>
			{/each}
		</ul>
	</nav>
</header>
