<script>
	// A column of dots on the right edge, one per section, showing where the reader is. The current section's dot
	// is filled and named; the others name themselves on hover or focus, and every dot jumps to its section.
	// Wide screens only: below that width the dots would sit on top of the charts.
	import { onMount } from 'svelte';

	let { sections } = $props(); // [{ id, label }], in page order

	let current = $state(-1); // index of the section the reader is in (-1 above the first one)

	onMount(() => {
		let frame = 0;
		// A section is "current" once its top passes 45% of the way down the screen.
		const update = () => {
			frame = 0;
			const line = innerHeight * 0.45;
			let i = -1;
			sections.forEach((s, k) => {
				const el = document.getElementById(s.id);
				if (el && el.getBoundingClientRect().top <= line) i = k;
			});
			current = i;
		};
		const schedule = () => (frame ||= requestAnimationFrame(update));
		update();
		addEventListener('scroll', schedule, { passive: true });
		addEventListener('resize', schedule);
		return () => {
			removeEventListener('scroll', schedule);
			removeEventListener('resize', schedule);
			cancelAnimationFrame(frame);
		};
	});

	function jump(e, id) {
		const el = document.getElementById(id);
		if (!el) return;
		e.preventDefault();
		const smooth = !matchMedia('(prefers-reduced-motion: reduce)').matches;
		el.scrollIntoView({ behavior: smooth ? 'smooth' : 'auto', block: 'start' });
		history.replaceState(null, '', `#${id}`);
	}
</script>

<nav class="progress ui" aria-label="Sections" data-testid="progress-dots">
	<ol>
		{#each sections as s, i (s.id)}
			<li class:current={i === current} class:passed={i < current}>
				<a href="#{s.id}" aria-current={i === current ? 'location' : undefined} onclick={(e) => jump(e, s.id)}>
					<span class="label">{s.label}</span>
					<span class="dot" aria-hidden="true"></span>
				</a>
			</li>
		{/each}
	</ol>
</nav>

<style>
	.progress {
		display: none;
	}
	@media (min-width: 1180px) {
		.progress {
			display: block;
			position: fixed;
			right: 18px;
			top: 50%;
			transform: translateY(-50%);
			z-index: 30;
		}
	}
	ol {
		display: flex;
		flex-direction: column;
		gap: 4px;
		margin: 0;
		padding: 0;
		list-style: none;
	}
	a {
		display: flex;
		align-items: center;
		justify-content: flex-end;
		gap: 10px;
		/* A generous hit area around a small dot */
		padding: 6px 4px;
		color: var(--ink-2);
		text-decoration: none;
	}
	.dot {
		width: 9px;
		height: 9px;
		border-radius: 50%;
		border: 1.5px solid var(--muted);
		background: transparent;
		transition:
			background 0.2s,
			border-color 0.2s,
			transform 0.2s;
	}
	.passed .dot {
		border-color: var(--ink-2);
		background: var(--ink-2);
	}
	.current .dot {
		border-color: var(--ink);
		background: var(--ink);
		transform: scale(1.35);
	}
	/* Names stay hidden except for the current section, or a dot being hovered or focused */
	.label {
		font-size: 12px;
		font-weight: 600;
		white-space: nowrap;
		padding: 2px 8px;
		border-radius: 999px;
		background: var(--surface);
		border: 1px solid var(--border);
		opacity: 0;
		transform: translateX(4px);
		transition:
			opacity 0.2s,
			transform 0.2s;
		pointer-events: none;
	}
	.current .label,
	a:hover .label,
	a:focus-visible .label {
		opacity: 1;
		transform: none;
	}
	.current .label {
		color: var(--ink);
	}
	a:hover .dot {
		border-color: var(--ink);
	}
	a:focus-visible {
		outline: none;
	}
	a:focus-visible .dot {
		outline: 2px solid var(--accent);
		outline-offset: 2px;
	}
	@media (prefers-reduced-motion: reduce) {
		.dot,
		.label {
			transition: none;
		}
	}
</style>
