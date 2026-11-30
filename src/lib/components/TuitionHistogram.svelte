<script>
	// D3 visualization 1: stacked histogram of schools by average published tuition & fees,
	// with a brush that selects a tuition range shared with the earnings chart.
	import * as d3 from 'd3';
	import { onMount, untrack } from 'svelte';
	import { CONTROLS, controlByKey, fmtInt, fmtUSD, fmtUSDk, tuitionOf } from '$lib/data/summarize.js';
	import { createTooltip } from './tooltip.js';
	import CollegeMark from './CollegeMark.svelte';
	import { collegePath } from './collegeMarks.js';

	let {
		schools,
		xMax,
		residency,
		range,
		colleges = [], // chosen colleges (school fields + display name + shape index `mark`), up to three
		height = 300,
		emphasis = null, // scroll-story highlight: control keys kept in color; others are grayed, not removed
		plain = false, // first story step: one neutral color, so the reader learns the chart before the school types
		onrange, // committed range: called once when a drag ends, since every chart recomputes from it
		onbrushing = null // live range while dragging, for a readout that keeps up with the pointer
	} = $props();

	const BIN = 2500;
	const GAP = 2;
	// The left margin is worked out in draw(): tick labels + the rotated y-axis title (one line, or wrapped
	// when the plot is too short for it).
	const MARGIN = { top: 22, right: 14, bottom: 46 };
	const Y_TITLE = `Number of schools in each ${fmtUSD(BIN)} tuition band`;
	const Y_TITLE_SIZE = 12;
	const Y_TITLE_LINE = 14;
	// A selected college's line and shape use its school type's color, like the search results and legend.
	const typeColor = (school) => controlByKey.get(school.control)?.color ?? 'var(--ink)';

	let width = $state(0);
	let svgEl;
	let tooltip;
	let brush;
	let brushKey = '';

	// Fixed axes: xMax (from the page) covers both residency modes and y is the tallest bin in
	// either mode, so toggling in-state/out-of-state never rescales the chart.
	function binCounts(mode) {
		const n = xMax / BIN;
		const bins = d3.range(n).map((i) => ({ i, x0: i * BIN, x1: (i + 1) * BIN, counts: { 1: 0, 2: 0, 3: 0 }, total: 0 }));
		for (const s of schools) {
			const t = tuitionOf(s, mode);
			if (t == null) continue;
			const b = bins[Math.min(n - 1, Math.floor(t / BIN))];
			b.counts[s.control] += 1;
			b.total += 1;
		}
		return bins;
	}
	const bins = $derived({ in: binCounts('in'), out: binCounts('out') });
	const yMax = $derived(Math.max(d3.max(bins.in, (b) => b.total), d3.max(bins.out, (b) => b.total)));

	onMount(() => {
		tooltip = createTooltip();
		return () => tooltip.destroy();
	});

	$effect(() => {
		if (!width || !svgEl) return;
		draw(bins[residency], range, colleges, width, height, plain);
	});

	// Emphasis only restyles existing bars, so story steps never redraw the chart or move the brush.
	$effect(() => applyEmphasis(emphasis));

	function applyEmphasis(keys) {
		if (!svgEl) return;
		d3.select(svgEl)
			.selectAll('g.bars path')
			.classed('dimmed', (d) => !!keys && !keys.includes(d.control.key));
	}

	function segPath(x0, x1, yBottom, yTop, r) {
		const h = yBottom - yTop;
		const rr = Math.max(0, Math.min(r, (x1 - x0) / 2, h));
		return `M${x0},${yBottom}V${yTop + rr}Q${x0},${yTop} ${x0 + rr},${yTop}H${x1 - rr}Q${x1},${yTop} ${x1},${yTop + rr}V${yBottom}Z`;
	}

	function draw(binData, range, colleges, width, height, plain) {
		const svg = d3.select(svgEl).attr('width', width).attr('height', height);
		const innerH = height - MARGIN.top - MARGIN.bottom;
		const y = d3.scaleLinear().domain([0, yMax]).nice().range([innerH, 0]);

		// Measure text in the chart's own font with a hidden scratch element.
		const probe = svg.selectAll('text.probe').data([null]).join('text').attr('class', 'probe').attr('visibility', 'hidden');
		const textW = (str, size) => probe.attr('font-size', size).text(str).node().getComputedTextLength();
		// Wrap the y title into as few lines as fit along the plot's height.
		const titleLines = [];
		for (const word of Y_TITLE.split(' ')) {
			const last = titleLines.length - 1;
			if (last >= 0 && textW(`${titleLines[last]} ${word}`, Y_TITLE_SIZE) <= innerH) titleLines[last] += ` ${word}`;
			else titleLines.push(word);
		}
		// d3's axis draws tick labels at 10px, 3px left of the plot.
		const tickW = d3.max(y.ticks(5), (t) => textW(fmtInt(t), 10)) ?? 0;
		probe.text('');
		const margin = { ...MARGIN, left: Math.ceil(tickW + 3 + 8 + titleLines.length * Y_TITLE_LINE + 2) };
		const innerW = width - margin.left - margin.right;
		const x = d3.scaleLinear().domain([0, xMax]).range([0, innerW]);

		const root = svg
			.selectAll('g.root')
			.data([null])
			.join('g')
			.attr('class', 'root')
			.attr('transform', `translate(${margin.left},${margin.top})`);

		// Y grid + axis
		root
			.selectAll('g.y-axis')
			.data([null])
			.join('g')
			.attr('class', 'y-axis')
			.call(
				d3
					.axisLeft(y)
					.ticks(5)
					.tickSize(-innerW)
					.tickFormat((d) => fmtInt(d))
			)
			.call((g) => g.select('.domain').remove())
			.call((g) => g.selectAll('.tick line').attr('stroke', 'var(--grid)'));
		// Y title: rotated to read bottom to top, centered on the plot, just inside the chart's left edge
		const yLabel = root
			.selectAll('text.y-label')
			.data([null])
			.join('text')
			.attr('class', 'y-label')
			.attr('transform', `translate(${-margin.left},${innerH / 2}) rotate(-90)`)
			.attr('text-anchor', 'middle')
			.attr('fill', 'var(--ink-2)')
			.attr('font-size', Y_TITLE_SIZE);
		yLabel
			.selectAll('tspan')
			.data(titleLines)
			.join('tspan')
			.attr('x', 0)
			.attr('y', (_, i) => Y_TITLE_SIZE + i * Y_TITLE_LINE)
			.text((d) => d);

		// X axis
		root
			.selectAll('g.x-axis')
			.data([null])
			.join('g')
			.attr('class', 'x-axis')
			.attr('transform', `translate(0,${innerH})`)
			.call(
				d3
					.axisBottom(x)
					.tickValues(d3.range(0, xMax + 1, innerW < 420 ? 20000 : 10000))
					.tickFormat(fmtUSDk)
					.tickSizeOuter(0)
			);
		root
			.selectAll('text.x-label')
			.data([null])
			.join('text')
			.attr('class', 'x-label')
			.attr('x', innerW)
			.attr('y', innerH + 38)
			.attr('text-anchor', 'end')
			.attr('fill', 'var(--ink-2)')
			.attr('font-size', 12)
			.text(
				// Narrow plots get a short title that fits the axis width
				innerW < 360
					? `Tuition & fees, ${residency === 'out' ? 'out-of-state' : 'in-state'}`
					: `Average published ${residency === 'out' ? 'out-of-state' : 'in-state'} tuition & fees per year`
			);

		// Stacked bars: Public at the baseline, then private nonprofit, then for-profit.
		const inRange = (b) => !range || (b.x1 > range[0] && b.x0 <= range[1]);
		const segs = [];
		for (const b of binData) {
			let cum = 0;
			const present = CONTROLS.filter((c) => b.counts[c.key] > 0);
			present.forEach((c, j) => {
				const n = b.counts[c.key];
				const yBottom = y(cum) - (j > 0 && !plain ? GAP : 0); // plain bars read as one solid stack
				const yTop = Math.min(y(cum + n), yBottom - 1);
				segs.push({ bin: b, control: c, n, yBottom, yTop, isTop: j === present.length - 1 });
				cum += n;
			});
		}
		root
			.selectAll('g.bars')
			.data([null])
			.join('g')
			.attr('class', 'bars')
			.selectAll('path')
			.data(segs, (d) => `${d.bin.i}-${d.control.key}`)
			.join('path')
			.attr('d', (d) =>
				segPath(x(d.bin.x0) + GAP / 2, x(d.bin.x1) - GAP / 2, d.yBottom, d.yTop, d.isTop ? 4 : 0)
			)
			.attr('fill', (d) => d.control.color)
			.attr('opacity', (d) => (inRange(d.bin) ? 1 : 0.22));
		applyEmphasis(untrack(() => emphasis));

		// Chosen colleges: a line at each one's tuition with its shape on top. One college also gets a name label
		// on the chart; with two or three, the legend names them, since labels would pile up when prices are close.
		const markData = colleges.map((c) => ({ school: c, t: tuitionOf(c, residency) })).filter((d) => d.t != null);
		// Shapes within a few pixels of each other step down a level so each stays visible
		const placed = [];
		for (const d of [...markData].sort((a, b) => a.t - b.t)) {
			let level = 0;
			while (placed.some((p) => p.level === level && Math.abs(p.px - x(d.t)) < 12)) level++;
			placed.push({ px: x(d.t), level });
			d.top = -6 + level * 13;
		}
		const mark = root
			.selectAll('g.school-mark')
			.data(markData, (d) => d.school.unitid)
			.join((enter) => {
				const g = enter.append('g').attr('class', 'school-mark').attr('pointer-events', 'none');
				g.append('line').attr('class', 'halo');
				g.append('line').attr('class', 'stem');
				g.append('path').attr('class', 'shape');
				g.append('text').attr('class', 'name');
				return g;
			});
		mark.attr('transform', (d) => `translate(${x(d.t)},0)`);
		// A surface-colored halo under the line keeps it visible over bars of the same color.
		mark.select('line.halo').attr('y1', (d) => d.top).attr('y2', innerH).attr('stroke', 'var(--surface)').attr('stroke-width', 4);
		mark.select('line.stem').attr('y1', (d) => d.top).attr('y2', innerH).attr('stroke', (d) => typeColor(d.school)).attr('stroke-width', 1.5);
		mark
			.select('path.shape')
			.attr('transform', (d) => `translate(0,${d.top})`)
			.attr('d', (d) => collegePath(d.school.mark, 70))
			.attr('fill', 'var(--surface)')
			.attr('stroke', (d) => typeColor(d.school))
			.attr('stroke-width', 2);
		// The label goes on whichever side of the marker has more room and is shortened to fit it
		// (about 6.8px per character at 12px bold), so it never runs past the chart.
		const roomRight = (d) => innerW + margin.right - x(d.t) - 10;
		const roomLeft = (d) => x(d.t) - 10; // stay clear of the rotated y-axis title
		const toRight = (d) => roomRight(d) >= roomLeft(d);
		const markLabel = (d) => {
			const value = ` · ${fmtUSD(d.t)}`;
			const chars = Math.floor((toRight(d) ? roomRight(d) : roomLeft(d)) / 6.8) - value.length;
			return `${truncate(d.school.name, Math.max(6, Math.min(40, chars)))}${value}`;
		};
		mark
			.select('text.name')
			.attr('y', (d) => d.top + 4)
			.attr('text-anchor', (d) => (toRight(d) ? 'start' : 'end'))
			.attr('dx', (d) => (toRight(d) ? 10 : -10))
			.attr('font-size', 12)
			.attr('font-weight', 600)
			.attr('fill', 'var(--ink)')
			.text((d) => (colleges.length === 1 ? markLabel(d) : ''));

		// Brush (re-created when the plot size changes)
		let brushG = root.select('g.brush');
		if (brushG.empty() || brushKey !== `${innerW}x${innerH}`) {
			brushG.remove();
			brushKey = `${innerW}x${innerH}`;
			brush = d3
				.brushX()
				.extent([
					[0, 0],
					[innerW, innerH]
				])
				.on('brush end', (event) => {
					if (!event.sourceEvent) return; // ignore programmatic moves
					const r = event.selection
						? event.selection.map((px) => Math.round(x.invert(px) / 100) * 100)
						: null;
					const next = r ? [Math.max(0, r[0]), Math.min(xMax, r[1])] : null;
					// While dragging, only the readout follows; the shared range (and every chart) updates on release.
					if (event.type === 'brush') onbrushing?.(next);
					else {
						onbrushing?.(null);
						onrange(next);
					}
				});
			brushG = root.append('g').attr('class', 'brush').call(brush);
			brushG.select('.selection').attr('fill', 'var(--select)').attr('fill-opacity', 0.08).attr('stroke', 'var(--select)');
			brushG
				.on('pointermove', (event) => {
					const [px] = d3.pointer(event, brushG.node());
					const b = bins[residency][Math.floor(x.invert(px) / BIN)];
					if (!b) return tooltip.hide();
					tooltip.show(
						{
							title: `${fmtUSD(b.x0)} – ${fmtUSD(b.x1 - 1)}`,
							rows: [
								...CONTROLS.map((c) => [c.label, `${fmtInt(b.counts[c.key])} schools`]),
								['All', `${fmtInt(b.total)} schools`]
							],
							note: 'Drag across the chart to select a tuition range.'
						},
						event.clientX,
						event.clientY
					);
				})
				.on('pointerleave', () => tooltip.hide());
		}
		// Keep the brush in sync with the shared range (e.g. after Reset or typed inputs).
		const current = d3.brushSelection(brushG.node());
		if (range) {
			const px = range.map((v) => x(Math.min(v, xMax)));
			if (!current || Math.abs(current[0] - px[0]) > 1 || Math.abs(current[1] - px[1]) > 1) {
				brushG.call(brush.move, px);
			}
		} else if (current) {
			brushG.call(brush.move, null);
		}
		mark.raise();
	}

	function truncate(s, n) {
		return s.length > n ? s.slice(0, n - 1) + '…' : s;
	}

	const ariaLabel = $derived(
		`Histogram of ${schools.length} schools by average published ${residency === 'out' ? 'out-of-state' : 'in-state'} tuition and fees, stacked by public, private nonprofit, and private for-profit.`
	);
</script>

<div class="legend ui" aria-hidden="true">
	{#if plain}
		<span class="key"><span class="swatch plain-swatch"></span>Colleges (all types)</span>
	{:else}
		{#each CONTROLS as c (c.key)}
			<span class="key" class:dimmed={emphasis && !emphasis.includes(c.key)}>
				<span class="swatch" style:background={c.color}></span>{c.label}
			</span>
		{/each}
	{/if}
	{#if colleges.length === 1}
		<span class="key"><CollegeMark index={colleges[0].mark} color={typeColor(colleges[0])} />Your school</span>
	{:else}
		{#each colleges as c (c.unitid)}
			<span class="key college-key" title={c.name}>
				<CollegeMark index={c.mark} color={typeColor(c)} /><span class="key-name">{c.name}</span>{` · ${fmtUSD(tuitionOf(c, residency))}`}
			</span>
		{/each}
	{/if}
</div>
{#if range}
	<p class="status ui" aria-live="polite">
		<span><span class="fade-key"></span>Faded bars fall outside your selected tuition range.</span>
	</p>
{/if}
<div class="chart" class:plain bind:clientWidth={width} style:min-height="{height}px">
	<svg bind:this={svgEl} role="img" aria-label={ariaLabel}></svg>
</div>

<style>
	.legend {
		display: flex;
		flex-wrap: wrap;
		gap: 6px 18px;
		font-size: 13px;
		color: var(--ink-2);
		margin-bottom: 4px;
	}
	.key {
		display: inline-flex;
		align-items: center;
		gap: 6px;
	}
	.swatch {
		width: 12px;
		height: 12px;
		border-radius: 3px;
	}
	.key.dimmed {
		color: var(--muted);
	}
	.key.dimmed .swatch {
		background: var(--dim) !important;
	}
	.status {
		display: flex;
		flex-wrap: wrap;
		gap: 4px 16px;
		margin: 0 0 4px;
		font-size: 12px;
		color: var(--ink-2);
	}
	.status > span {
		display: inline-flex;
		align-items: center;
		gap: 6px;
	}
	.fade-key {
		width: 12px;
		height: 12px;
		border-radius: 3px;
		background: var(--c-public);
		opacity: 0.22;
	}
	.chart :global(g.bars path.dimmed) {
		fill: var(--dim);
	}
	/* Plain mode: every segment shares one color, so the stacks read as single bars */
	.chart.plain :global(g.bars path) {
		fill: var(--ink-3);
	}
	.plain-swatch {
		background: var(--ink-3);
	}
	@media (prefers-reduced-motion: no-preference) {
		.chart :global(g.bars path) {
			transition:
				fill 250ms ease,
				opacity 250ms ease;
		}
	}
	/* A compared college in the legend: shape, name (shortened, full name on hover) and its tuition */
	.college-key {
		max-width: 100%;
		white-space: nowrap;
	}
	.key-name {
		display: inline-block;
		max-width: 220px;
		overflow: hidden;
		text-overflow: ellipsis;
		vertical-align: bottom;
	}
	.chart {
		width: 100%;
	}
	.chart :global(.brush .overlay) {
		cursor: crosshair;
	}
</style>
