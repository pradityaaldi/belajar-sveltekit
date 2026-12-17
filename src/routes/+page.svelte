<script lang="ts">
	import IndonesiaChoropleth from '#lib/components/IndonesiaChoropleth.svelte';

	const helloworld: string = "kajskdfj";
</script>

<svelte:head>
	<title>Belajar SvelteKit</title>
</svelte:head>

<h1 class="text-2xl font-semibold">Welcome to SvelteKit</h1>
<p class="mt-2 text-slate-600">
    Visit <a class="underline hover:text-slate-900" href="https://svelte.dev/docs/kit">svelte.dev/docs/kit</a> to read the
    documentation
</p>

<section class="mt-10">
    <IndonesiaChoropleth />
</section>
