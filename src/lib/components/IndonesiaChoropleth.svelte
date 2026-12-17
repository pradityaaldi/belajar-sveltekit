<script lang="ts">
	import { geoMercator, geoPath } from 'd3-geo';
	import { scaleThreshold } from 'd3-scale';
	import { schemeBlues } from 'd3-scale-chromatic';
	import { feature, mesh } from 'topojson-client';
	import type { FeatureCollection, Geometry } from 'geojson';
	import type { GeometryCollection, Topology } from 'topojson-specification';
	import topoData from '#lib/data/indonesia-38-provinces.topo.json';
	import { provincePopulation } from '#lib/data/provinces.ts';

	type ProvinceProps = { KODE_PROV: string; PROVINSI: string };
	type ProvinceObjects = { 'indonesia-38-prov-topo': GeometryCollection<ProvinceProps> };

	type Area = {
		name: string;
		d: string;
		value: number | undefined;
		fill: string;
	};

	const WIDTH = 800;
	const HEIGHT = 300;

	// Data TopoJSON 38 provinsi -> fitur GeoJSON + garis batas antarprovinsi.
	const topology = topoData as unknown as Topology<ProvinceObjects>;
	const object = topology.objects['indonesia-38-prov-topo'];
	const provinces = feature(
		topology,
		object
	) as unknown as FeatureCollection<Geometry, ProvinceProps>;
	const borders = mesh(topology, object, (a, b) => a !== b);

	// Proyeksi Mercator yang dipaskan ke kotak gambar.
	const projection = geoMercator().fitExtent(
		[
			[8, 8],
			[WIDTH - 8, HEIGHT - 8]
		],
		provinces
	);
	const path = geoPath(projection);
	const borderPath = path(borders) ?? '';

	// Sebaran penduduk Indonesia sangat miring (Jakarta s.d. Jawa Barat), jadi kelas
	// dibuat dengan ambang batas yang tidak seragam agar semua provinsi tetap terbaca.
	// 8 kelas, skala Blues dari #deebf7 sampai #08306b (kelas paling pucat dilewati).
	const thresholds = [1.5e6, 2.5e6, 4e6, 6e6, 9e6, 13e6, 25e6];
	const colors = schemeBlues[9].slice(1);
	const color = scaleThreshold(thresholds, colors);

	const numberFormat = new Intl.NumberFormat('id-ID');
	const inMillions = (value: number) =>
		(value / 1_000_000).toLocaleString('id-ID', { maximumFractionDigits: 1 });
	const legend = colors.map((swatch, index) => {
		const min = thresholds[index - 1];
		const max = thresholds[index];
		const range =
			min === undefined
				? `< ${inMillions(max)}`
				: max === undefined
					? `> ${inMillions(min)}`
					: `${inMillions(min)}–${inMillions(max)}`;
		return { color: swatch, range };
	});

	const values = new Map(Object.entries(provincePopulation));
	const formatValue = (value: number | undefined) =>
		value === undefined ? 'Data belum tersedia' : `${numberFormat.format(value)} jiwa`;

	const areas: Area[] = provinces.features.map((f) => {
		const name = f.properties.PROVINSI;
		const value = values.get(name);
		return {
			name,
			d: path(f) ?? '',
			value,
			fill: value === undefined ? '#e2e8f0' : color(value)
		};
	});
	const areasByName = new Map(areas.map((area) => [area.name, area]));

	let hovered = $state<Area | null>(null);

	function handlePointerOver(event: PointerEvent) {
		const name = (event.target as SVGElement).dataset.name;
		hovered = name ? (areasByName.get(name) ?? null) : null;
	}
</script>

<figure class="rounded-xl border border-slate-200 bg-white p-4 shadow-sm sm:p-6">
	<figcaption class="mb-2">
		<h2 class="text-lg font-semibold text-slate-900">Peta Sebaran Penduduk Indonesia</h2>
		<p class="text-sm text-slate-500">
			Jumlah penduduk per provinsi, pertengahan 2025 (Badan Pusat Statistik).
		</p>
	</figcaption>

	<svg
		viewBox="0 0 {WIDTH} {HEIGHT}"
		class="block h-auto w-full rounded-lg bg-sky-50/60"
		role="img"
		aria-label="Peta choropleth jumlah penduduk 38 provinsi di Indonesia"
		onpointerover={handlePointerOver}
		onpointerleave={() => (hovered = null)}
	>
		{#each areas as area (area.name)}
			<path d={area.d} fill={area.fill} data-name={area.name} class="cursor-pointer">
				<title>{area.name}: {formatValue(area.value)}</title>
			</path>
		{/each}

		<path
			d={borderPath}
			fill="none"
			stroke="white"
			stroke-width="0.75"
			stroke-linejoin="round"
			pointer-events="none"
		/>

		{#if hovered}
			<path
				d={hovered.d}
				fill="none"
				stroke="#0f172a"
				stroke-width="1.5"
				stroke-linejoin="round"
				pointer-events="none"
			/>
		{/if}
	</svg>

	<div class="mt-4">
		<p class="text-xs font-medium text-slate-600">Jumlah penduduk (juta jiwa)</p>
		<div class="mt-2 flex gap-1">
			{#each legend as item (item.range)}
				<div class="flex min-w-0 flex-1 flex-col">
					<div
						class="h-3 rounded-sm ring-1 ring-slate-900/5"
						style="background-color: {item.color}"
					></div>
					<span class="mt-1 whitespace-nowrap text-[10px] text-slate-500 sm:text-xs"
						>{item.range}</span
					>
				</div>
			{/each}
		</div>
	</div>

	<div class="mt-4 flex items-center justify-between gap-2 rounded-lg bg-slate-50 px-3 py-2 text-sm">
		{#if hovered}
			<span class="font-medium text-slate-900">{hovered.name}</span>
			<span class="text-slate-600">{formatValue(hovered.value)}</span>
		{:else}
			<span class="text-slate-500">Arahkan kursor ke provinsi untuk melihat detailnya.</span>
		{/if}
	</div>

	<p class="mt-3 text-xs text-slate-400">
		Sumber: BPS, proyeksi penduduk pertengahan 2025. Batas provinsi:
		<a
			class="underline hover:text-slate-600"
			href="https://github.com/denyherianto/indonesia-geojson-topojson-maps-with-38-provinces"
			target="_blank"
			rel="noreferrer">Indonesia GeoJSON &amp; TopoJSON Maps (CC BY 4.0)</a
		>.
	</p>
</figure>
