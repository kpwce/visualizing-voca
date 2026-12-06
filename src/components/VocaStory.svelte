<script>
	import { onMount } from "svelte";
	import * as d3 from "d3";
	import scrollama from "scrollama";
	import "d3-transition";

	// Optional prop if you know your header height (e.g. "64px"), otherwise auto-detected
	let { headerHeight = null } = $props();

	let scrollContainer;
	let graphicEl;
	let chartEl;
	let activeStep = $state(0);
	let prefersReducedMotion = $state(false);
	let resolvedHeaderOffset = $state("0px");

	const steps = [
		{
			html: `Consider this Spring 2025 reading from American poet and educator Terrance Hayes, which can be found <a href="https://voca.arizona.edu/reading/terrance-hayes-february-13-2025">here</a>.`,
		},
		{
			html: `Poetry readings are more than just poetry. They often begin with an introduction to the reading.`,
		},
		{
			html: `Readers also can give commentary about their work to enrich how the audience experiences a poem.`,
		},
		{
			html: `But at the heart of the reading are the poems.`,
		},
		{
			html: `Some were published long ago. Some were published recently. Some were unpublished at the time, or uncollected. To explore the uncollected, take a look at <a href="./visualizing-voca/understanding-the-uncollected" class="internal-link">Understanding the Uncollected</a>.`,
		},
		{
			html: `The poems and themes from one reading are put into conversation with other readings in Voca through subject tags. To explore tags in depth, take a look at <a href="./visualizing-voca/tumultuous-tags" class="internal-link">Tumultuous Tags</a>.`,
		},
		{
			html: `Sometimes moderators or the live audience get to ask questions after a reading. But what about those watching online? See <a href="./visualizing-voca/making-metapoetry" class="internal-link">Making Metapoetry</a> for some ideas on how to actively participate in these poetic conversations.`,
		},
	];

	const colorMap = {
		Introduction: "#E07A5F",
		Commentary: "#457B6D",
		Poem: "#3D405B",
		"Q&A": "#D4A373",
	};

	const allTypes = new Set(Object.keys(colorMap));

	onMount(() => {
		const motionQuery = window.matchMedia("(prefers-reduced-motion: reduce)");
		prefersReducedMotion = motionQuery.matches;

		let scroller = null;
		let svg = null;
		let rectangles = null;
		let rectangleLabels = null;
		let parsedData = [];

		function measureHeader() {
			if (headerHeight) {
				resolvedHeaderOffset = headerHeight;
				return parseFloat(headerHeight) || 0;
			}
			const siteHeader = document.querySelector("header, nav[aria-label='Primary'], .navbar");
			if (siteHeader) {
				const style = window.getComputedStyle(siteHeader);
				if (style.position === "fixed" || style.position === "sticky") {
					const h = Math.ceil(siteHeader.getBoundingClientRect().height);
					resolvedHeaderOffset = `${h}px`;
					return h;
				}
			}
			resolvedHeaderOffset = "0px";
			return 0;
		}

		function getEnabledTypes(stepIndex, isStatic) {
			if (isStatic) return allTypes;
			const enabled = new Set();
			if (stepIndex >= 1) enabled.add("Introduction");
			if (stepIndex >= 2) enabled.add("Commentary");
			if (stepIndex >= 3) enabled.add("Poem");
			if (stepIndex >= 6) enabled.add("Q&A");
			return enabled;
		}

		function updateChart(stepIndex, instant = false) {
			if (!rectangles || !rectangleLabels) return;

			const isStatic = prefersReducedMotion;
			const enabledTypes = getEnabledTypes(stepIndex, isStatic);
			const duration = instant || isStatic ? 0 : 300;

			rectangles
				.transition()
				.duration(duration)
				.attr("fill", (d) =>
					enabledTypes.has(d.Type) ? colorMap[d.Type] ?? "#d3d3d3" : "#d3d3d3"
				);

			rectangleLabels
				.transition()
				.duration(duration)
				.text((d) => {
					if (isStatic) return `${d.Track} (${d.Type})`;
					if (stepIndex === 4) return d.Published || d.Track;
					if (stepIndex === 5) return d.Tags || d.Track;
					return d.Track;
				});
		}

		function handleResize() {
			const headerPx = measureHeader();
			if (!chartEl || !parsedData.length) return;

			const width = chartEl.clientWidth || 340;
			const isDesktop = window.innerWidth >= 900;
			const padTop = 6;
			const padBottom = 14;

			const maxAvailableHeight = isDesktop
				? window.innerHeight - headerPx - 64
				: Math.max(180, (window.innerHeight - headerPx) * 0.42);

			const usableHeight = maxAvailableHeight - padTop - padBottom;
			const rawRowStep = Math.floor(usableHeight / parsedData.length);
			const rowStep = isDesktop
				? Math.min(26, Math.max(16, rawRowStep))
				: Math.min(20, Math.max(11, rawRowStep));

			const gap = Math.max(2, Math.round(rowStep * 0.18));
			const squareSize = Math.max(8, rowStep - gap);
			const totalHeight = padTop + parsedData.length * rowStep + padBottom;

			if (svg) {
				svg
					.attr("viewBox", `0 0 ${width} ${totalHeight}`)
					.attr("preserveAspectRatio", "xMinYMin meet")
					.attr("width", "100%")
					.attr("height", totalHeight);
			}

			if (rectangles) {
				rectangles
					.attr("width", squareSize)
					.attr("height", squareSize)
					.attr("y", (_, i) => padTop + i * rowStep);
			}

			if (rectangleLabels) {
				rectangleLabels
					.attr("x", 8 + squareSize)
					.attr("y", (_, i) => padTop + i * rowStep + squareSize / 2)
					.style("font-size", `${Math.max(9.5, Math.min(13, squareSize))}px`);
			}

			if (scroller && !prefersReducedMotion) {
				scroller.resize();
			}
		}

		function setupScroller() {
			if (prefersReducedMotion) {
				if (scroller) {
					scroller.destroy();
					scroller = null;
				}
				updateChart(steps.length - 1, true);
				return;
			}

			if (scroller) scroller.destroy();

			const headerPx = measureHeader();
			const isDesktop = window.innerWidth >= 900;
			const mobileChartBottom = (headerPx + window.innerHeight * 0.44) / window.innerHeight;
			const offset = isDesktop ? 0.55 : Math.min(0.85, Math.max(0.6, mobileChartBottom + 0.12));

			scroller = scrollama();
			scroller
				.setup({
					step: ".scroll__text .step",
					offset,
					debug: false,
				})
				.onStepEnter((response) => {
					activeStep = response.index;
					updateChart(response.index, false);
				});
		}

		function handleMotionChange(e) {
			prefersReducedMotion = e.matches;
			setupScroller();
			handleResize();
		}

		measureHeader();
		motionQuery.addEventListener("change", handleMotionChange);
		window.addEventListener("resize", handleResize);

		svg = d3
			.select(chartEl)
			.append("svg")
			.attr("role", "img")
			.attr("aria-label", "Timeline breakdown of Terrance Hayes Spring 2025 poetry reading");

		d3.csv("./visualizing-voca/visualization_data/terrance_hayes.csv").then((data) => {
			parsedData = data;

			rectangles = svg
				.selectAll("rect")
				.data(data)
				.join("rect")
				.attr("x", 4)
				.attr("fill", "#d3d3d3")
				.attr("rx", 3);

			rectangleLabels = svg
				.selectAll("text.label")
				.data(data)
				.join("text")
				.attr("class", "label")
				.attr("text-anchor", "start")
				.attr("dominant-baseline", "central")
				.attr("fill", "#202124")
				.style("font-family", "Baskerville, Georgia, Times, 'Times New Roman', serif");

			handleResize();
			setupScroller();
			updateChart(activeStep, true);
		});

		return () => {
			motionQuery.removeEventListener("change", handleMotionChange);
			window.removeEventListener("resize", handleResize);
			if (scroller) scroller.destroy();
		};
	});
</script>

<div id="readings-chart"></div>

<section
	id="scroll"
	class:is-reduced-motion={prefersReducedMotion}
	style:--header-offset={resolvedHeaderOffset}
	bind:this={scrollContainer}
>
<!-- Gemini was used to make this component accessible (reduced motion case) -->
	<div class="scroll__graphic" bind:this={graphicEl}>
		{#if prefersReducedMotion}
			<ul class="legend" aria-label="Segment types">
				{#each Object.entries(colorMap) as [label, color]}
					<li>
						<span class="swatch" style:background-color={color}></span>
						{label}
					</li>
				{/each}
			</ul>
		{/if}
		<div class="chart" bind:this={chartEl}></div>
	</div>

	<div class="scroll__text">
		{#each steps as step, i}
			<div
				class="step"
				class:is-active={prefersReducedMotion || activeStep === i}
				data-step={i}
			>
				<p>{@html step.html}</p>
			</div>
		{/each}
	</div>
</section>

<style>
	/* Base / Mobile-First Scrollytelling Layout */
	#scroll {
		position: relative;
		display: flex;
		flex-direction: column;
		width: 100%;
		max-width: 1200px;
		margin: 1.5rem auto 0;
		padding: 0 1rem;
		box-sizing: border-box;
	}

	.scroll__graphic {
		position: -webkit-sticky;
		position: sticky;
		top: var(--header-offset, 0px);
		width: 100%;
		z-index: 10;
		display: flex;
		flex-direction: column;
		justify-content: center;
		background: rgba(255, 255, 255, 0.97);
		padding: 0.5rem 0 0.75rem;
		box-sizing: border-box;
	}

	.chart {
		width: 100%;
		overflow: visible;
	}

	.chart :global(svg) {
		display: block;
		width: 100%;
		height: auto;
		max-height: calc(44dvh - var(--header-offset, 0px));
	}

	.scroll__text {
		position: relative;
		width: 100%;
		max-width: 32rem;
		margin: 0 auto;
		padding-top: 8dvh;
		z-index: 20;
	}

	.step {
		margin: 0 auto 60dvh auto;
		padding: 1.15rem 1.35rem;
		background-color: rgba(255, 255, 255, 0.98);
		border: 2px solid #202124;
		border-radius: 8px;
		box-shadow: 0 4px 20px rgba(0, 0, 0, 0.12);
		opacity: 0.25;
		transition: opacity 150ms ease-in-out;
	}

	.step.is-active {
		opacity: 1;
	}

	.step:last-child {
		margin-bottom: 30dvh;
	}

	.step p {
		font-size: clamp(1rem, 2.2vw, 1.2rem);
		line-height: 1.55;
		margin: 0;
	}

	/* Desktop Side-by-Side Layout */
	@media (min-width: 900px) {
		#scroll {
			display: grid;
			grid-template-columns: minmax(0, 1.1fr) minmax(0, 0.9fr);
			gap: 2.5rem;
			align-items: start;
			padding: 0 2rem;
		}

		.scroll__graphic {
			min-height: calc(100dvh - var(--header-offset, 0px));
			background: transparent;
			padding: 1.5rem 0;
		}

		.chart :global(svg) {
			max-height: calc(100dvh - var(--header-offset, 0px) - 3rem);
		}

		.scroll__text {
			max-width: none;
			padding-top: 35dvh;
		}

		.step {
			margin-bottom: 70dvh;
		}

		.step:last-child {
			margin-bottom: 45dvh;
		}
	}

	/* Reduced Motion: Static Editorial Layout */
	@media (prefers-reduced-motion: reduce) {
		#scroll {
			display: grid;
			grid-template-columns: 1fr;
			gap: 2rem;
		}

		@media (min-width: 900px) {
			#scroll {
				grid-template-columns: minmax(0, 1fr) minmax(0, 1fr);
			}
		}

		.scroll__graphic {
			position: static;
			min-height: auto;
			background: transparent;
			padding: 0;
		}

		.chart :global(svg) {
			max-height: none;
		}

		.scroll__text {
			padding-top: 0;
		}

		.step,
		.step:last-child {
			opacity: 1;
			transition: none;
			margin: 0 0 1.25rem 0;
			box-shadow: none;
		}
	}

	#scroll.is-reduced-motion .scroll__graphic {
		position: static;
		min-height: auto;
		background: transparent;
	}

	#scroll.is-reduced-motion .chart :global(svg) {
		max-height: none;
	}

	#scroll.is-reduced-motion .scroll__text {
		padding-top: 0;
	}

	#scroll.is-reduced-motion .step {
		opacity: 1;
		transition: none;
		margin: 0 0 1.25rem 0;
		box-shadow: none;
	}

	/* Legend shown only in static reduced-motion mode */
	.legend {
		display: flex;
		flex-wrap: wrap;
		gap: 0.75rem 1.25rem;
		list-style: none;
		padding: 0 0 1rem 0;
		margin: 0;
		font-size: 0.9rem;
	}

	.legend li {
		display: flex;
		align-items: center;
		gap: 0.4rem;
	}

	.swatch {
		width: 14px;
		height: 14px;
		border-radius: 3px;
		display: inline-block;
	}
</style>