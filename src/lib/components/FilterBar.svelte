<script>
	// The reader's filters (college, public-school price, tuition range). The same bar sits above every chart,
	// step 1 included, but each copy lists only the filters that change its chart (`show`). The page owns the
	// state, so a change in any copy shows up in all of them.
	// Where the price toggle only matters through the tuition range (it decides which colleges fall in the
	// range), it is not listed on its own: the range chip names it and its editor holds the toggle.
	// On phones the bar can fold into a one-line summary to save room in the sticky chart panels.
	import SchoolSearch from './SchoolSearch.svelte';
	import CollegeMark from './CollegeMark.svelte';
	import { MAX_COLLEGES } from './collegeMarks.js';
	import { fmtInt, fmtUSD, fmtUSDk, schoolsInRange, tuitionOf } from '$lib/data/summarize.js';

	let {
		idPrefix, // unique per copy, for the inputs' ids
		show = ['college', 'price', 'tuition'], // the filters that change this chart
		searchId = undefined, // id for the college search (defaults to `${idPrefix}-school`)
		schools,
		colleges = [], // chosen colleges, in order: [{ unitid, name, mark }] (name already says which one, if shared)
		onschool, // (school) => void: add a college
		onremoveschool, // (unitid) => void
		residency,
		onresidency, // ('in' | 'out') => void
		range = null,
		onrange, // ([lo, hi] | null) => void
		xMax,
		count = null, // schools in the range
		collapsible = true, // fold into a summary line on phones
		children = null // extra controls for this chart, shown after the shared ones
	} = $props();

	const hasCollege = $derived(show.includes('college'));
	const hasPrice = $derived(show.includes('price'));
	const hasTuition = $derived(show.includes('tuition'));
	const priceInRange = $derived(hasTuition && !hasPrice);

	let open = $state(false);
	// The tuition range is a two-handle slider that sits in the bar itself, over a thin histogram of the
	// colleges, so it never opens over the chart.
	// ---- Slider ----
	const STEP = 500; // dollars per slider step
	const BIN = 2500; // the cost chart's band width
	// While a handle moves, `draft` holds the live range; the shared range (and every chart) updates on release,
	// like the cost chart's brush. With nothing chosen, the handles sit at the two ends ("any").
	let draft = $state(null);
	const shown = $derived(draft ?? range ?? [0, xMax]);
	const isAll = (r) => r[0] <= 0 && r[1] >= xMax;
	function slide(end, value) {
		const v = +value;
		const [lo, hi] = shown;
		// The handles can't cross: each stops one step short of the other
		draft = end === 'lo' ? [Math.min(v, hi - STEP), hi] : [lo, Math.max(v, lo + STEP)];
	}
	// Pointer dragging is handled here rather than by the inputs, so a press anywhere on the slider moves the
	// nearer handle (when the handles overlap, the drag's direction picks one). Keys still go to the inputs.
	let sliderEl = $state(null);
	let dragEnd = null; // 'lo' | 'hi' | 'tie' while a pointer drags
	function valueAt(clientX) {
		const box = sliderEl.getBoundingClientRect();
		const half = parseFloat(getComputedStyle(sliderEl).getPropertyValue('--thumb-half')) || 9;
		const f = (clientX - box.left - half) / Math.max(1, box.width - 2 * half);
		return Math.min(xMax, Math.max(0, Math.round((f * xMax) / STEP) * STEP));
	}
	function onSliderDown(e) {
		if (e.button !== 0) return;
		e.preventDefault();
		const v = valueAt(e.clientX);
		const [lo, hi] = shown;
		const dLo = Math.abs(v - lo);
		const dHi = Math.abs(v - hi);
		dragEnd = dLo < dHi ? 'lo' : dHi < dLo ? 'hi' : v < lo ? 'lo' : v > hi ? 'hi' : 'tie';
		sliderEl.setPointerCapture(e.pointerId);
		if (dragEnd !== 'tie') pointTo(dragEnd, v);
	}
	function onSliderMove(e) {
		if (!dragEnd) return;
		const v = valueAt(e.clientX);
		if (dragEnd === 'tie') {
			if (v === shown[0] || v === shown[1]) return; // wait for a direction
			dragEnd = v < shown[0] ? 'lo' : 'hi';
		}
		pointTo(dragEnd, v);
	}
	function onSliderUp() {
		if (!dragEnd) return;
		dragEnd = null;
		commit();
	}
	function pointTo(end, v) {
		slide(end, v);
		// Keep keyboard focus on the handle being dragged, so arrow keys carry on from it
		sliderEl.querySelector(`input[data-end="${end}"]`)?.focus({ preventScroll: true });
	}
	function commit() {
		if (!draft) return;
		onrange(isAll(draft) ? null : draft); // both handles at the ends means no range
		draft = null;
	}
	// Mini histogram: schools per $2,500 band at the current price (in-state or out-of-state), as in the cost chart
	const bins = $derived.by(() => {
		const n = Math.max(1, Math.ceil(xMax / BIN));
		const counts = new Array(n).fill(0);
		for (const s of schools ?? []) {
			const t = tuitionOf(s, residency);
			if (t != null) counts[Math.min(n - 1, Math.floor(t / BIN))]++;
		}
		return counts;
	});
	const binMax = $derived(Math.max(1, ...bins));
	const liveCount = $derived(schoolsInRange(schools ?? [], residency, shown).size);
	const pct = (v) => (xMax ? (v / xMax) * 100 : 0);

	const resLabel = $derived(residency === 'out' ? 'Out-of-state' : 'In-state');
	const rangeLabel = $derived(range ? `${fmtUSDk(range[0])}–${fmtUSDk(range[1])}` : 'any');
</script>

{#snippet priceToggle()}
	<div class="segmented res" role="group" aria-label="Public schools’ price">
		<button aria-pressed={residency === 'in'} onclick={() => onresidency('in')}>In-state</button>
		<button aria-pressed={residency === 'out'} onclick={() => onresidency('out')}>Out-of-state</button>
	</div>
{/snippet}

<div class="fb-wrap">
<div class="filter-bar ui" class:collapsible class:open class:has-colleges={hasCollege && colleges.length} role="group" aria-label="Filters for this chart" data-testid="{idPrefix}-filters">
	{#if collapsible}
		<button class="summary" aria-expanded={open} aria-controls="{idPrefix}-filter-controls" onclick={() => (open = !open)}>
			<span class="title">Filters</span>
			<span class="sum-text">
				{#if hasCollege}<span class:on={colleges.length}
						>{colleges.length ? `${colleges[0].name}${colleges.length > 1 ? ` + ${colleges.length - 1} more` : ''}` : 'No college'}</span
					>{/if}
				{#if hasPrice}<span class="sep">{resLabel}</span>{/if}
				{#if hasTuition}<span class="sep" class:on={range}
						>{range ? `Tuition ${rangeLabel}${priceInRange ? ` ${resLabel.toLowerCase()}` : ''}` : 'Any tuition'}</span
					>{/if}
			</span>
			<span class="edit">{open ? 'Done' : 'Edit'}</span>
		</button>
	{/if}
	<div class="controls" id="{idPrefix}-filter-controls">
		{#if hasCollege}
			{#each colleges as c (c.unitid)}
				<span class="college-chip" title={c.name}>
					<CollegeMark index={c.mark} />
					<span class="chip-name">{c.name}</span>
					<button class="x" aria-label="Remove {c.name}" title="Remove {c.name}" onclick={() => onremoveschool(c.unitid)}>×</button>
				</span>
			{/each}
		{/if}
		{#if hasCollege && colleges.length < MAX_COLLEGES}
			<div class="college">
				<SchoolSearch
					id={searchId ?? `${idPrefix}-school`}
					compact
					{schools}
					exclude={colleges.map((c) => c.unitid)}
					placeholder={colleges.length ? 'Compare another college' : 'Find your college'}
					onselect={onschool}
				/>
			</div>
		{/if}
		{#if hasPrice}{@render priceToggle()}{/if}
		{#if hasTuition}
			<!-- The tuition range lives in the bar: a two-handle slider over a thin histogram of how many colleges
			     charge each price, with the range and its school count beside it. Nothing opens over the chart. -->
			<div class="range" role="group" aria-label="Tuition range">
				<span class="range-label" aria-hidden="true">Tuition</span>
				<div class="slide-stack">
					<svg class="mini" viewBox="0 0 {bins.length} 1" preserveAspectRatio="none" aria-hidden="true">
						{#each bins as c, i (i)}
							<rect
								x={i + 0.08}
								width="0.84"
								y={1 - c / binMax}
								height={c / binMax}
								class:in={!isAll(shown) && (i + 1) * BIN > shown[0] && i * BIN < shown[1]}
							/>
						{/each}
					</svg>
					<!-- The two range inputs inside are the accessible controls; this is only the surface pointers drag on -->
					<!-- svelte-ignore a11y_no_static_element_interactions -->
					<div
						class="slider"
						style="--lo: {pct(shown[0])}%; --hi: {pct(shown[1])}%"
						bind:this={sliderEl}
						onpointerdown={onSliderDown}
						onpointermove={onSliderMove}
						onpointerup={onSliderUp}
						onpointercancel={onSliderUp}
						onlostpointercapture={onSliderUp}
					>
						<div class="track" aria-hidden="true"><span class="fill" class:all={isAll(shown)}></span></div>
						<input
							type="range"
							min="0"
							max={xMax}
							step={STEP}
							data-end="lo"
							data-testid="{idPrefix}-tuition-lo"
							value={shown[0]}
							aria-label="Lowest tuition"
							aria-valuetext={fmtUSD(shown[0])}
							oninput={(e) => slide('lo', e.currentTarget.value)}
							onchange={commit}
						/>
						<input
							type="range"
							min="0"
							max={xMax}
							step={STEP}
							data-end="hi"
							data-testid="{idPrefix}-tuition-hi"
							value={shown[1]}
							aria-label="Highest tuition"
							aria-valuetext={fmtUSD(shown[1])}
							oninput={(e) => slide('hi', e.currentTarget.value)}
							onchange={commit}
						/>
					</div>
				</div>
				<span class="readout" class:on={!isAll(shown)} data-testid="{idPrefix}-tuition" aria-live="polite">
					{#if isAll(shown)}Any tuition{:else}<strong>{fmtUSDk(shown[0])}–{fmtUSDk(shown[1])}</strong>{/if}
					<span class="count">· {fmtInt(liveCount)} {liveCount === 1 ? 'school' : 'schools'}</span>
				</span>
				{#if range}
					<button class="clear" aria-label="Clear the tuition range" title="Clear the tuition range" onclick={() => onrange(null)}>×</button>
				{/if}
				<!-- Where the bar has no price switch of its own, it appears once a range is set (the range depends on it) -->
				{#if priceInRange && range}{@render priceToggle()}{/if}
			</div>
		{/if}
		{@render children?.()}
	</div>
</div>
</div>

<style>
	/* The wrapper spans the chart's width, so its size decides what fits; the bar itself hugs its controls */
	.fb-wrap {
		position: relative;
		z-index: 4; /* the college list drops down over the chart below */
		container-type: inline-size;
	}
	.filter-bar {
		/* One look for every control in the bar: same height, border, corner and type size */
		--ctl-h: 30px;
		--ctl-border: 1px solid var(--axis);
		--ctl-radius: 8px;
		width: fit-content;
		max-width: 100%;
		margin: 0 0 10px;
		padding: 7px 10px;
		font-size: 13px;
		color: var(--ink-2);
		background: var(--surface);
		border: 1px solid var(--border);
		border-radius: 10px;
	}
	/* The college search, price switch and any chart-specific controls share the first line; the tuition range
	   always takes a line of its own beneath them, so the slider never runs past the bar's edge */
	.controls {
		display: flex;
		flex-wrap: wrap;
		align-items: center;
		gap: 8px 10px;
	}
	@container (max-width: 640px) {
		.filter-bar {
			width: auto;
		}
		.controls {
			flex-wrap: wrap;
		}
	}
	.title {
		font-size: 12px;
		font-weight: 600;
		letter-spacing: 0.06em;
		text-transform: uppercase;
		color: var(--ink-2);
	}
	/* A chosen college: its shape, its name (shortened, full name on hover) and a remove button */
	.college-chip {
		position: relative;
		display: inline-flex;
		flex-shrink: 0;
		align-items: center;
		gap: 6px;
		max-width: 220px;
		height: var(--ctl-h);
		padding: 0 30px 0 9px;
		font-size: 13px;
		font-weight: 600;
		color: var(--ink);
		background: var(--surface);
		border: var(--ctl-border);
		border-radius: var(--ctl-radius);
	}
	.chip-name {
		min-width: 0;
		overflow: hidden;
		white-space: nowrap;
		text-overflow: ellipsis;
	}
	/* With college chips the bar spans its column and wraps, so up to three colleges always fit */
	.has-colleges {
		width: auto;
	}
	.has-colleges .controls {
		flex-wrap: wrap;
	}
	.has-colleges .college {
		flex-basis: 200px;
	}
	.college {
		flex: 1 1 260px;
		min-width: 170px;
		max-width: 300px;
	}
	/* The price switch and the tuition range keep their size; the college field is the one that gives way */
	.segmented.res,
	.range {
		flex-shrink: 0;
	}
	.segmented.res button {
		white-space: nowrap;
	}
	.segmented.res {
		height: var(--ctl-h);
		border: var(--ctl-border);
		border-radius: var(--ctl-radius);
	}
	.segmented.res button {
		padding: 0 10px;
		font-size: 13px;
	}
	.segmented.res button + button {
		border-left: var(--ctl-border);
	}
	/* ---- Tuition range, in the bar: label, histogram-over-slider, readout, clear ---- */
	.range {
		--thumb: 14px;
		--thumb-half: 7px;
		order: 10; /* after any chart-specific controls, which stay on the first line */
		flex: 1 0 100%;
		display: flex;
		align-items: center;
		gap: 8px;
		height: var(--ctl-h);
		min-width: 0;
	}
	.range-label {
		font-weight: 600;
		color: var(--ink);
	}
	/* The histogram sits right above the track, both inset by half a handle so the bars line up with prices */
	.slide-stack {
		display: flex;
		flex-direction: column;
		justify-content: flex-end;
		width: 240px;
		max-width: 50%;
		height: 100%;
	}
	.mini {
		display: block;
		width: 100%;
		height: 12px;
		padding: 0 var(--thumb-half);
		box-sizing: border-box;
		overflow: visible;
	}
	.mini rect {
		fill: var(--axis);
	}
	.mini rect.in {
		fill: var(--ink-2);
	}
	/* Two native range inputs share one track, so each handle stays keyboard- and screen-reader-friendly; the
	   pointer goes to the slider itself (see onSliderDown), so neither input blocks the other */
	.slider {
		position: relative;
		flex: none;
		height: var(--thumb);
		margin-bottom: 1px;
		cursor: pointer;
		touch-action: none; /* a drag on the slider moves a handle, not the page */
	}
	.track {
		position: absolute;
		left: var(--thumb-half);
		right: var(--thumb-half);
		top: 50%;
		height: 3px;
		transform: translateY(-50%);
		background: var(--grid);
		border-radius: 2px;
	}
	.fill {
		position: absolute;
		top: 0;
		bottom: 0;
		left: var(--lo);
		right: calc(100% - var(--hi));
		background: var(--ink);
		border-radius: 2px;
	}
	/* With no range chosen the whole track is "in", drawn quietly */
	.fill.all {
		background: var(--muted);
	}
	.slider input[type='range'] {
		position: absolute;
		inset: 0;
		width: 100%;
		height: 100%;
		margin: 0;
		background: none;
		pointer-events: none;
		-webkit-appearance: none;
		appearance: none;
	}
	.slider input[type='range']::-webkit-slider-runnable-track {
		background: none;
		border: 0;
	}
	.slider input[type='range']::-moz-range-track {
		background: none;
		border: 0;
	}
	.slider input[type='range']::-webkit-slider-thumb {
		-webkit-appearance: none;
		width: var(--thumb);
		height: var(--thumb);
		border-radius: 50%;
		background: var(--surface);
		border: 2px solid var(--ink);
		box-shadow: 0 1px 2px rgba(0, 0, 0, 0.2);
	}
	.slider input[type='range']::-moz-range-thumb {
		width: var(--thumb);
		height: var(--thumb);
		box-sizing: border-box;
		border-radius: 50%;
		background: var(--surface);
		border: 2px solid var(--ink);
		box-shadow: 0 1px 2px rgba(0, 0, 0, 0.2);
	}
	.slider input[type='range']:focus-visible {
		outline: none;
	}
	.slider input[type='range']:focus-visible::-webkit-slider-thumb {
		outline: 2px solid var(--accent);
		outline-offset: 2px;
	}
	.slider input[type='range']:focus-visible::-moz-range-thumb {
		outline: 2px solid var(--accent);
		outline-offset: 2px;
	}
	/* The readout has a fixed width (room for "$62.5K–$62.5K · 1,876 schools"): if it grew while a handle is
	   dragged, the bar could shift the slider under the pointer */
	.readout {
		width: 15.5em;
		overflow: hidden;
		text-overflow: ellipsis;
		white-space: nowrap;
		font-variant-numeric: tabular-nums;
		color: var(--muted);
	}
	.readout.on {
		color: var(--ink-2);
	}
	.readout strong {
		font-weight: 600;
		color: var(--ink);
	}
	/* In narrow chart columns the school count gives way first, so the rest stays readable */
	@container (max-width: 680px) {
		.readout {
			width: 7.5em;
		}
		.readout .count {
			display: none;
		}
	}
	.clear {
		width: 22px;
		height: 22px;
		margin-left: -6px;
		padding: 0;
		font-size: 16px;
		line-height: 1;
		color: var(--ink-2);
		background: transparent;
		border: 0;
		border-radius: 999px;
		cursor: pointer;
	}
	.clear:hover {
		color: var(--ink);
		background: var(--wash);
	}
	/* Clear button inside the right edge of a college chip, the same as the college search's */
	.x {
		position: absolute;
		right: 4px;
		top: 50%;
		transform: translateY(-50%);
		width: 22px;
		height: 22px;
		padding: 0;
		font-size: 16px;
		line-height: 1;
		color: var(--ink-2);
		background: transparent;
		border: 0;
		border-radius: 999px;
		cursor: pointer;
	}
	.x:hover {
		color: var(--ink);
		background: var(--wash);
	}
	.summary {
		display: none;
	}

	@media (max-width: 600px) {
		.filter-bar {
			width: auto;
		}
		/* 16px keeps iOS Safari from zooming in when an input is focused */
		/* On a phone the range takes its own row, with a wider slider and bigger handles for fingers */
		.range {
			--thumb: 22px;
			--thumb-half: 11px;
			flex-basis: 100%;
			height: auto;
		}
		.slide-stack {
			flex: 1;
			width: auto;
			max-width: none;
		}
		.college {
			flex-basis: 100%;
			max-width: none;
		}
		/* Up to three college chips share one row on a phone; the full names are in the table and legends */
		.college-chip {
			flex: 0 1 auto;
			min-width: 0;
			max-width: calc((100% - 20px) / 3);
		}
		/* Phones: a one-line summary that opens the controls */
		.collapsible {
			padding: 0;
		}
		.collapsible .summary {
			display: flex;
			align-items: center;
			gap: 8px;
			width: 100%;
			padding: 6px 10px;
			font-size: 13px;
			text-align: left;
			color: var(--ink-2);
			background: transparent;
			border: 0;
			cursor: pointer;
		}
		.sum-text {
			flex: 1;
			min-width: 0;
			overflow: hidden;
			white-space: nowrap;
			text-overflow: ellipsis;
		}
		.sum-text .sep:not(:first-child)::before {
			content: ' · ';
		}
		.sum-text .on {
			font-weight: 600;
			color: var(--ink);
		}
		.edit {
			padding: 1px 9px;
			font-weight: 600;
			color: var(--ink);
			border: var(--ctl-border);
			border-radius: var(--ctl-radius);
		}
		.collapsible .controls {
			display: none;
			padding: 4px 10px 10px;
		}
		.collapsible.open .controls {
			display: flex;
		}
	}
</style>
