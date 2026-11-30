<script>
	// D3 visualization 2: for each major, the spread of programs' reported median earnings
	// across colleges (middle 50% interval + median program), all schools vs. the selected
	// tuition range, with the share of bachelor's degrees alongside.
	// The earnings scale is fixed: the shared range (xDomain) fills the visible plot, and the plot carries on past
	// either end as far as anything drawn reaches, so readers scroll sideways to see it. Major names and shares sit in
	// their own SVG, which stays put while the plot scrolls.
	import * as d3 from 'd3';
	import { onMount, untrack } from 'svelte';
	import { MIN_PROGRAMS_FOR_INTERVAL, fmtInt, fmtPct, fmtUSD, fmtUSDk } from '$lib/data/summarize.js';
	import { createTooltip } from './tooltip.js';
	import { COLLEGE_GLYPHS, collegePath } from './collegeMarks.js';

	let {
		rows, // [{ cip, title, nat, sel }] in display order; nat/sel are summarizeMajors entries
		hasRange,
		xDomain,
		shareMax,
		rowHeight = 38, // wide layout row height; the page shrinks it so the chart fits a sticky slot
		emphasis = null, // scroll-story highlight: CIPs kept at full strength; other rows dimmed, not removed
		selectedMajor = null,
		colleges = [], // chosen colleges: [{ name, mark, earn: Map cip -> program }], up to three
		onselect
	} = $props();

	let width = $state(0);
	let headEl; // fixed SVG: major names and share of degrees
	let svgEl; // scrolling SVG: the earnings plot
	let scrollEl;
	let tooltip;
	let view = null; // { lo, k }: the plot's lowest value and its pixels per dollar, from the last draw
	let leftValue = null; // earnings value at the left edge of the visible plot, kept across redraws
	let edges = $state({ left: false, right: false }); // more plot hidden to either side

	// Narrow screens use compact one-line rows so the whole chart fits beside the story text.
	const compact = $derived(width < 640);
	const rowH = $derived(compact ? 24 : Math.max(28, Math.min(38, rowHeight)));
	const axisTop = 30;
	const axisBottom = 40;
	const height = $derived(axisTop + rows.length * rowH + axisBottom);

	onMount(() => {
		tooltip = createTooltip();
		return () => tooltip.destroy();
	});

	$effect(() => {
		if (!width || !svgEl || !headEl) return;
		draw(rows, hasRange, selectedMajor, colleges, width, height, compact, rowH);
	});

	// Emphasis only toggles classes on existing rows, so story steps never redraw the chart.
	$effect(() => applyEmphasis(emphasis));

	function applyEmphasis(cips) {
		if (!svgEl || !headEl) return;
		d3.selectAll([headEl, svgEl])
			.selectAll('g.head, g.row')
			.classed('dimmed', (d) => !!cips && !cips.includes(d.cip))
			.classed('emph', (d) => !!cips && cips.includes(d.cip));
	}

	// A row is split across the two SVGs, so hovering either half lights up both.
	function setHover(cip, on) {
		d3.selectAll([headEl, svgEl]).selectAll(`[data-cip="${cip}"]`).classed('hover', on);
	}

	function updateEdges() {
		const { scrollLeft, scrollWidth, clientWidth } = scrollEl;
		edges = { left: scrollLeft > 1, right: scrollLeft + clientWidth < scrollWidth - 1 };
	}

	function onscroll() {
		if (view) leftValue = view.lo + scrollEl.scrollLeft / view.k;
		updateEdges();
	}

	// Every earnings value the plot draws: each interval's ends (or each program, for small samples) and the
	// chosen colleges' marks.
	function drawnValues(rows, hasRange, colleges) {
		const out = [];
		for (const d of rows) {
			for (const s of [d.nat, hasRange ? d.sel : null]) {
				if (!s?.n) continue;
				if (s.n >= MIN_PROGRAMS_FOR_INTERVAL) out.push(s.p25, s.p75);
				else out.push(...s.earn);
			}
			for (const c of colleges) {
				const v = c.earn.get(d.cip)?.earn;
				if (v != null) out.push(v);
			}
		}
		return out;
	}

	function truncate(s, n) {
		return s.length > n ? s.slice(0, n - 1) + '…' : s;
	}

	function draw(rows, hasRange, selectedMajor, colleges, width, height, compact, rowH) {
		// Wide layouts add the rank column's width on top, so names keep their room
		const labelW = compact ? Math.max(110, Math.min(170, width * 0.36)) : Math.min(250, Math.max(170, width * 0.27)) + 30;
		const shareW = compact ? 0 : 104;
		const plotX0 = compact ? labelW + 12 : labelW + shareW + 24;
		const plotX1 = width - 14;
		// The fixed SVG ends a little short of the plot, leaving the plot room for the first tick label.
		const gutter = compact ? 16 : 18;
		const headW = plotX0 - gutter;
		// xDomain fills the visible plot (plotX0 to plotX1), which sets the pixels per dollar. The plot then runs on,
		// at that scale, out to the lowest and highest values drawn, rounded out to $10K.
		const k = (plotX1 - plotX0) / (xDomain[1] - xDomain[0]);
		const drawn = drawnValues(rows, hasRange, colleges);
		const lo = drawn.length ? Math.min(xDomain[0], Math.floor(d3.min(drawn) / 10000) * 10000) : xDomain[0];
		const hi = drawn.length ? Math.max(xDomain[1], Math.ceil(d3.max(drawn) / 10000) * 10000) : xDomain[1];
		const x = d3.scaleLinear().domain([lo, hi]).range([gutter, gutter + (hi - lo) * k]);
		const plotW = x(hi) + (width - plotX1);
		// Ends of the visible plot before any scrolling, in the plot's own coordinates
		const vx0 = x(xDomain[0]);
		const vx1 = x(xDomain[1]);
		const share = d3.scaleLinear().domain([0, shareMax]).range([0, shareW - 44]).clamp(true);
		const trackY = rowH / 2; // vertical center of the earnings marks within a row
		const twoLineLabels = !compact && rowH >= 32;
		// Rank column: rows arrive in ranked order (by degrees or by pay, per the page's sort), so a row's rank is
		// its position. Names start after it.
		const rankW = compact ? 22 : 30;
		const nameX = 8 + rankW;
		const head = d3.select(headEl).attr('width', headW).attr('height', height);
		const svg = d3.select(svgEl).attr('width', plotW).attr('height', height);
		head.selectAll('*').remove();
		svg.selectAll('*').remove();

		// Same tick spacing as the visible range alone would get, continued across the whole plot
		const step = d3.tickStep(xDomain[0], xDomain[1], width < 480 ? 4 : 7);
		const ticks = d3.range(Math.ceil(lo / step) * step, hi + step / 2, step);
		// Vertical gridlines + axes
		svg
			.append('g')
			.selectAll('line')
			.data(ticks)
			.join('line')
			.attr('x1', (d) => x(d))
			.attr('x2', (d) => x(d))
			.attr('y1', axisTop)
			.attr('y2', height - axisBottom)
			.attr('stroke', 'var(--grid)');
		svg
			.append('g')
			.attr('transform', `translate(0,${axisTop})`)
			.call(d3.axisTop(x).tickValues(ticks).tickFormat(fmtUSDk).tickSize(0).tickPadding(8))
			.call((g) => g.select('.domain').remove());
		svg
			.append('g')
			.attr('transform', `translate(0,${height - axisBottom})`)
			.call(d3.axisBottom(x).tickValues(ticks).tickFormat(fmtUSDk).tickSizeOuter(0))
			.call((g) => g.select('.domain').attr('stroke', 'var(--axis)'));
		head
			.append('text')
			.attr('x', nameX - 8)
			.attr('y', axisTop - 10)
			.attr('text-anchor', 'end')
			.attr('font-size', 12)
			.attr('fill', 'var(--ink-2)')
			.text('#');
		if (!compact) {
			head
				.append('text')
				.attr('x', labelW + 8)
				.attr('y', axisTop - 10)
				.attr('font-size', 12)
				.attr('fill', 'var(--ink-2)')
				.text('Share of degrees');
		}

		// Each row has two halves: g.head in the fixed SVG (name, share) and g.row in the plot (earnings)
		const rowGroups = (parent, cls) =>
			parent
				.append('g')
				.selectAll(`g.${cls}`)
				.data(rows, (d) => d.cip)
				.join('g')
				.attr('class', cls)
				.attr('data-cip', (d) => d.cip)
				.attr('transform', (_, i) => `translate(0,${axisTop + i * rowH})`);
		const rowHead = rowGroups(head, 'head');
		const row = rowGroups(svg, 'row');

		// Hit target / selection highlight spans the full row. Each half runs a little past its SVG's edge, where
		// it is clipped, so the two halves meet square instead of showing rounded corners in the middle.
		const hit = (sel, x0, w) =>
			sel
				.append('rect')
				.attr('class', 'hit')
				.attr('x', x0)
				.attr('width', w)
				.attr('height', rowH)
				.attr('rx', 6)
				.attr('fill', (d) => (d.cip === selectedMajor ? 'var(--select-wash)' : 'transparent'))
				.style('cursor', 'pointer')
				.on('click', (_, d) => onselect(d.cip))
				.on('pointerenter', (_, d) => setHover(d.cip, true))
				.on('pointermove', (event, d) => tooltip.show(tooltipContent(d, hasRange), event.clientX, event.clientY))
				.on('pointerleave', (_, d) => {
					setHover(d.cip, false);
					tooltip.hide();
				});
		hit(row, -8, plotW + 8);
		hit(rowHead, 0, headW + 8)
			.attr('tabindex', 0)
			.attr('role', 'button')
			.attr('aria-label', (d) => `${rows.indexOf(d) + 1}. ${d.title}: show programs in this major`)
			.on('keydown', (event, d) => {
				if (event.key === 'Enter' || event.key === ' ') {
					event.preventDefault();
					onselect(d.cip);
				}
			})
			.on('focus', function (event, d) {
				const r = this.getBoundingClientRect();
				tooltip.show(tooltipContent(d, hasRange), r.left + headW, r.bottom);
			})
			.on('blur', () => tooltip.hide());

		const lg = rowHead.append('g').attr('class', 'marks').attr('pointer-events', 'none');
		const g = row.append('g').attr('class', 'marks').attr('pointer-events', 'none');

		// Rank numbers, right-aligned so 9 and 10 line up
		lg.append('text')
			.attr('class', 'rank')
			.attr('x', nameX - 8)
			.attr('y', twoLineLabels ? rowH / 2 - 3 : rowH / 2 + 4)
			.attr('text-anchor', 'end')
			.attr('font-size', compact ? 11.5 : 13)
			.attr('font-weight', 700)
			.attr('fill', (d) => (d.cip === selectedMajor ? 'var(--ink)' : 'var(--muted)'))
			.style('font-variant-numeric', 'tabular-nums')
			.text((_, i) => i + 1);

		// Labels
		lg.append('text')
			.attr('x', nameX)
			.attr('y', twoLineLabels ? rowH / 2 - 3 : rowH / 2 + 4)
			.attr('font-size', compact ? 11.5 : 13)
			.attr('font-weight', (d) => (d.cip === selectedMajor ? 700 : 500))
			.attr('fill', 'var(--ink)')
			.text((d) => truncate(d.title, Math.floor(((compact ? headW - 8 : labelW) - rankW) / (compact ? 6.3 : 6.9))));
		if (twoLineLabels) {
			lg.append('text')
				.attr('x', nameX)
				.attr('y', rowH / 2 + 11)
				.attr('font-size', 11)
				.attr('fill', 'var(--muted)')
				.text((d) => {
					const n = (hasRange ? d.sel : d.nat)?.n ?? 0;
					// A chosen college offers this major but has no mark to show: say why.
					const hidden = colleges.filter((c) => c.earn.has(d.cip) && c.earn.get(d.cip).earn == null);
					if (hidden.length) {
						const why =
							colleges.length > 1
								? `${hidden.length} suppressed`
								: hidden[0].earn.get(d.cip).note === 'DUP'
									? 'yours at other campus'
									: 'yours suppressed';
						return truncate(`${fmtInt(n)} program${n === 1 ? '' : 's'} · ${why}`, Math.floor((labelW - 8 - rankW) / 5.6));
					}
					return `${fmtInt(n)} program${n === 1 ? '' : 's'} report earnings`;
				});
		}

		// Degree share bars (wide layout; compact rows show share in the tooltip and story labels)
		if (!compact) {
			const sx = labelW + 8;
			lg.append('rect')
				.attr('x', sx)
				.attr('y', rowH / 2 - (hasRange ? 7 : 4))
				.attr('height', hasRange ? 5 : 8)
				.attr('width', (d) => share(d.nat.share ?? 0))
				.attr('rx', 2)
				.attr('fill', hasRange ? 'var(--band-national)' : 'var(--ink-2)');
			if (hasRange) {
				lg.append('rect')
					.attr('x', sx)
					.attr('y', rowH / 2 + 1)
					.attr('height', 5)
					.attr('width', (d) => share(d.sel?.share ?? 0))
					.attr('rx', 2)
					.attr('fill', 'var(--select)');
			}
			lg.append('text')
				.attr('x', (d) => sx + share(Math.max(d.nat.share ?? 0, hasRange ? (d.sel?.share ?? 0) : 0)) + 5)
				.attr('y', rowH / 2 + 4)
				.attr('font-size', 11)
				.attr('fill', 'var(--ink-2)')
				.style('font-variant-numeric', 'tabular-nums')
				.text((d) => fmtPct(hasRange ? (d.sel?.share ?? 0) : d.nat.share));
		}

		// Earnings: all schools
		const natBandH = compact ? 8 : hasRange ? 12 : 10;
		const nat = g.filter((d) => d.nat.n >= MIN_PROGRAMS_FOR_INTERVAL);
		nat.append('rect')
			.attr('x', (d) => x(d.nat.p25))
			.attr('width', (d) => Math.max(2, x(d.nat.p75) - x(d.nat.p25)))
			.attr('y', trackY - natBandH / 2)
			.attr('height', natBandH)
			.attr('rx', 3)
			.attr('fill', hasRange ? 'var(--band-national)' : 'var(--ink-2)')
			.attr('fill-opacity', hasRange ? 1 : 0.32);
		nat.append('circle')
			.attr('cx', (d) => x(d.nat.p50))
			.attr('cy', trackY)
			.attr('r', compact ? 4 : 4.5)
			.attr('fill', hasRange ? 'var(--surface)' : 'var(--ink)')
			.attr('stroke', hasRange ? 'var(--band-national-ink)' : 'var(--surface)')
			.attr('stroke-width', 2);
		smallSample(g.filter((d) => d.nat.n > 0 && d.nat.n < MIN_PROGRAMS_FOR_INTERVAL), (d) => d.nat, hasRange ? 'var(--band-national-ink)' : 'var(--ink)');
		g.filter((d) => d.nat.n === 0)
			.append('text')
			.attr('x', vx0)
			.attr('y', trackY + 4)
			.attr('font-size', 11)
			.attr('fill', 'var(--muted)')
			.text('No program reports earnings');

		// Earnings: selected tuition range
		if (hasRange) {
			const sel = g.filter((d) => d.sel && d.sel.n >= MIN_PROGRAMS_FOR_INTERVAL);
			sel.append('rect')
				.attr('x', (d) => x(d.sel.p25))
				.attr('width', (d) => Math.max(2, x(d.sel.p75) - x(d.sel.p25)))
				.attr('y', trackY - 2)
				.attr('height', 4)
				.attr('rx', 2)
				.attr('fill', 'var(--select)');
			sel.append('circle')
				.attr('cx', (d) => x(d.sel.p50))
				.attr('cy', trackY)
				.attr('r', compact ? 4.5 : 5)
				.attr('fill', 'var(--select)')
				.attr('stroke', 'var(--surface)')
				.attr('stroke-width', 2);
			smallSample(g.filter((d) => d.sel && d.sel.n > 0 && d.sel.n < MIN_PROGRAMS_FOR_INTERVAL), (d) => d.sel, 'var(--select)');
			// Placed on the side away from the all-schools band (and the college's diamond beside it)
			const bandOnRight = (d) => d.nat?.n > 0 && x(d.nat.p50) > (vx0 + vx1) / 2;
			g.filter((d) => !d.sel || d.sel.n === 0)
				.append('text')
				.attr('x', (d) => (bandOnRight(d) ? vx0 + 4 : vx1))
				.attr('y', trackY + 4)
				.attr('text-anchor', (d) => (bandOnRight(d) ? 'start' : 'end'))
				.attr('font-size', 11)
				.attr('fill', 'var(--ink-2)')
				.attr('paint-order', 'stroke')
				.attr('stroke', 'var(--surface)')
				.attr('stroke-width', 3)
				.text('none reported in range');
		}

		// Each chosen college's program in this major, in its own shape. With two or three colleges each gets
		// its own thin lane in the row, so close values sit side by side instead of on top of each other.
		const lanes = colleges.length;
		const laneGap = lanes > 1 ? Math.min(7, (rowH - 12) / (lanes - 1)) : 0;
		colleges.forEach((c, i) => {
			const laneY = trackY + (i - (lanes - 1) / 2) * laneGap;
			const val = (d) => c.earn.get(d.cip)?.earn;
			g.filter((d) => val(d) != null)
				.append('path')
				.attr('class', 'college-mark')
				.attr('data-mark', c.mark)
				.attr('transform', (d) => `translate(${x(val(d))},${laneY})`)
				.attr('d', collegePath(c.mark, lanes > 1 ? 64 : 90))
				.attr('fill', 'var(--surface)')
				.attr('stroke', 'var(--ink)')
				.attr('stroke-width', 2);
		});

		// Direct labels for the median program (all schools), shown only on rows a story step emphasizes.
		g.filter((d) => d.nat.n >= MIN_PROGRAMS_FOR_INTERVAL)
			.append('text')
			.attr('class', 'value-label')
			.each(function (d) {
				const text = compact ? fmtUSD(d.nat.p50) : `${fmtUSD(d.nat.p50)} median program`;
				const fits = x(d.nat.p75) + 8 + text.length * 6.2 <= vx1;
				d3.select(this)
					.attr('x', fits ? x(d.nat.p75) + 8 : x(d.nat.p25) - 8)
					.attr('text-anchor', fits ? 'start' : 'end')
					.text(text);
			})
			.attr('y', trackY + 4)
			.attr('font-size', 11.5)
			.attr('font-weight', 700)
			.attr('fill', 'var(--ink)')
			.attr('paint-order', 'stroke')
			.attr('stroke', 'var(--surface)')
			.attr('stroke-width', 4);

		view = { lo, k };
		scrollEl.scrollLeft = ((leftValue ?? xDomain[0]) - lo) * k;
		updateEdges();
		applyEmphasis(untrack(() => emphasis));

		function smallSample(sel, get, color) {
			sel.each(function (d) {
				d3.select(this)
					.selectAll('circle.small')
					.data(get(d).earn)
					.join('circle')
					.attr('class', 'small')
					.attr('cx', (v) => x(v))
					.attr('cy', trackY)
					.attr('r', 3.5)
					.attr('fill', 'none')
					.attr('stroke', color)
					.attr('stroke-width', 1.5);
			});
		}
	}

	function tooltipContent(d, hasRange) {
		const describe = (s) =>
			s && s.n >= MIN_PROGRAMS_FOR_INTERVAL
				? `${fmtUSD(s.p50)} (middle 50%: ${fmtUSDk(s.p25)}–${fmtUSDk(s.p75)})`
				: s && s.n > 0
					? `${s.n} program${s.n === 1 ? '' : 's'} only`
					: 'not reported';
		const rows = [
			['Median program, all schools', describe(d.nat)],
			['Programs reporting, all schools', fmtInt(d.nat.n)],
			['Share of degrees, all schools', fmtPct(d.nat.share)]
		];
		if (hasRange) {
			rows.push(
				['Median program, selected range', describe(d.sel)],
				['Programs reporting, selected range', fmtInt(d.sel?.n ?? 0)],
				['Share of degrees, selected range', fmtPct(d.sel?.share ?? 0)]
			);
		}
		if (d.earn_nat != null) rows.push(['All graduates nationally (Scorecard)', fmtUSD(d.earn_nat)]);
		for (const c of colleges) {
			const p = c.earn.get(d.cip);
			if (!p) continue;
			rows.push([
				`${COLLEGE_GLYPHS[c.mark]} ${truncate(c.name, 30)}`,
				p.earn != null ? fmtUSD(p.earn) : p.note === 'DUP' ? 'shown at another campus' : 'suppressed'
			]);
		}
		return {
			title: d.title,
			rows,
			note: `Earnings reported for programs holding ${fmtPct((hasRange ? d.sel?.coverage : d.nat.coverage) ?? 0, 0)} of this major's degrees${hasRange ? ' in the range' : ''}. Click to see every program.`
		};
	}
</script>

<div class="chart" bind:clientWidth={width}>
	<svg class="heads" bind:this={headEl} role="group" aria-label="Majors: choose one to see its programs"></svg>
	<div class="plot" class:more-left={edges.left} class:more-right={edges.right}>
		<div class="scroller" bind:this={scrollEl} {onscroll}>
			<svg bind:this={svgEl} role="group" aria-label="Earnings by major: one row per major"></svg>
		</div>
	</div>
	<!-- Outside the scroller so it stays put; sits where the axis title always has, under the visible range -->
	<span class="axis-title" style:top="{height - 17}px">
		{width < 480 ? 'Program median earnings, 1 yr (2024 $)' : 'Programs’ median earnings 1 year after graduating (2024 $)'}
	</span>
</div>

<style>
	.chart {
		width: 100%;
		display: flex;
		align-items: flex-start;
		position: relative;
	}
	/* Clipped, so each row's hit area ends square where the plot's begins */
	.chart svg.heads {
		flex: none;
		overflow: hidden;
	}
	.plot {
		position: relative;
		flex: 1 1 auto;
		min-width: 0;
	}
	.scroller {
		overflow-x: auto;
		overflow-y: hidden;
		overscroll-behavior-x: contain;
	}
	/* A thin scrollbar that stays visible (macOS hides overlay scrollbars until you scroll), so the extra range is findable */
	.scroller::-webkit-scrollbar {
		height: 8px;
	}
	.scroller::-webkit-scrollbar-thumb {
		background: var(--axis);
		border-radius: 4px;
	}
	.scroller::-webkit-scrollbar-thumb:hover {
		background: var(--muted);
	}
	/* Fades at an edge with more plot past it */
	.plot::before,
	.plot::after {
		content: '';
		position: absolute;
		top: 0;
		bottom: 8px;
		width: 24px;
		pointer-events: none;
		opacity: 0;
		z-index: 1;
	}
	.plot::before {
		left: 0;
		background: linear-gradient(to right, var(--surface), transparent);
	}
	.plot::after {
		right: 0;
		background: linear-gradient(to left, var(--surface), transparent);
	}
	.plot.more-left::before,
	.plot.more-right::after {
		opacity: 1;
	}
	.axis-title {
		position: absolute;
		right: 14px;
		font-size: 12px;
		line-height: 1;
		white-space: nowrap;
		color: var(--ink-2);
		pointer-events: none;
	}
	.chart :global(g.hover > rect.hit) {
		fill: var(--wash);
	}
	.chart :global(rect.hit:focus-visible) {
		outline: none;
		stroke: var(--accent);
		stroke-width: 2;
	}
	/* Story emphasis: dimmed rows stay in place (and stay hoverable), they are not filtered out. */
	.chart :global(g.row.dimmed > g.marks),
	.chart :global(g.head.dimmed > g.marks) {
		opacity: 0.2;
	}
	.chart :global(g.row .value-label) {
		opacity: 0;
	}
	.chart :global(g.row.emph .value-label) {
		opacity: 1;
	}
	@media (prefers-reduced-motion: no-preference) {
		.chart :global(g.row > g.marks),
		.chart :global(g.head > g.marks),
		.chart :global(g.row .value-label) {
			transition: opacity 250ms ease;
		}
	}
</style>
