<!-- code largely from https://observablehq.com/@d3/zoomable-circle-packing -->
<script>
  import { hierarchy, pack } from "d3-hierarchy";
  import { select } from "d3-selection";
  import { interpolateZoom } from "d3-interpolate";
  import { scaleOrdinal } from "d3-scale";
  import { schemeTableau10 } from "d3-scale-chromatic";
  import { zoom as d3Zoom } from "d3-zoom";
  import "d3-transition";

  let { data, width = 800, height = 800, duration = 750 } = $props();

  let container;

  $effect(() => {
    if (!container || !data) return;

    const root = pack().size([width, height]).padding(3)(
      hierarchy(data)
        .sum((d) => d.value || 0)
        .sort((a, b) => b.value - a.value),
    );

    const nodes = root.descendants().slice(1);
    const color = scaleOrdinal(schemeTableau10);

    root.each((d) => {
      let ancestor = d;
      while (ancestor.depth > 1) ancestor = ancestor.parent;
      d.categoryColor = d.depth === 0 ? "#334155" : color(ancestor.data.name);
    });

    let focus = root;
    let view = [root.x, root.y, root.r * 2];
    let isTransitioning = false;

    const host = select(container);
    host.selectAll("*").remove();

    const svg = host
      .append("svg")
      .attr("viewBox", `0 0 ${width} ${height}`)
      .attr("role", "img")
      .attr("aria-label", `Zoomable circle packing chart of ${data.name || "data"}`);

    const background = svg
      .append("rect")
      .attr("width", width)
      .attr("height", height)
      .attr("fill", "transparent");

    const viewport = svg.append("g");

    const circles = viewport
      .append("g")
      .selectAll("circle")
      .data(nodes)
      .join("circle")
      .attr("fill", (d) => d.categoryColor)
      .attr("fill-opacity", (d) => (d.children ? 0.85 : 0.65))
      .attr("stroke", "#ffffff")
      .attr("stroke-width", 1.5)
      .attr("role", (d) => (d.children ? "button" : "graphics-symbol"))
      .attr("aria-label", (d) => {
        const val = d.value ? `, value ${d.value}` : "";
        const action = d.children ? ". Press Enter to zoom in" : "";
        return `${d.data.name}${val}${action}`;
      })
      .style("cursor", (d) => (d.children ? "pointer" : "default"));

    const labels = viewport
      .append("g")
      .attr("text-anchor", "middle")
      .style("pointer-events", "none")
      .selectAll("text")
      .data(nodes)
      .join("text")
      .attr("dy", "0.35em")
      .text((d) => d.data.name);

    const breadcrumb = svg
      .append("text")
      .attr("class", "breadcrumb")
      .attr("x", 16)
      .attr("y", 28);

    function getTransform(d, v) {
      const k = width / v[2];
      const x = (d.x - v[0]) * k + width / 2;
      const y = (d.y - v[1]) * k + height / 2;
      return `translate(${x},${y})`;
    }

    function getFontSize(d) {
      const k = width / view[2];
      const charCount = Math.max(d.data.name.length, 4);
      const maxFitSize = (d.r * k * 1.7) / (charCount * 0.6);
      return `${Math.max(10, Math.min(maxFitSize, 20))}px`;
    }

    function updateUI() {
      circles.attr("tabindex", (d) => (d.parent === focus ? "0" : "-1"));

      labels
        .style("opacity", (d) => (!isTransitioning && d.parent === focus ? 1 : 0))
        .style("font-size", getFontSize);

      const ancestors = focus.ancestors().reverse();
      breadcrumb.selectAll("tspan").remove();

      ancestors.forEach((node, index) => {
        if (index > 0) {
          breadcrumb.append("tspan").attr("fill", "#64748b").text(" / ");
        }

        const isCurrent = node === focus;
        const crumb = breadcrumb
          .append("tspan")
          .text(node.data.name || "Root")
          .style("cursor", isCurrent ? "default" : "pointer")
          .style("text-decoration", isCurrent ? "none" : "underline");

        if (!isCurrent) {
          crumb.on("click", (event) => {
            event.stopPropagation();
            zoom(node);
          });
        }
      });
    }

    function zoomTo(v) {
      const k = width / v[2];
      view = v;

      circles
        .attr("transform", (d) => getTransform(d, v))
        .attr("r", (d) => d.r * k);

      labels.attr("transform", (d) => getTransform(d, v));
    }

    function zoom(target) {
      if (focus === target) return;

      focus = target;
      isTransitioning = true;
      updateUI();

      svg.interrupt();

      svg
        .transition()
        .duration(duration)
        .tween("zoom", () => {
          const i = interpolateZoom(view, [target.x, target.y, target.r * 2]);
          return (t) => zoomTo(i(t));
        })
        .on("end", () => {
          isTransitioning = false;
          updateUI();

          if (document.activeElement?.tagName === "circle") {
            circles.filter((d) => d.parent === focus).node()?.focus();
          }
        });
    }

    circles
      .on("click", (event, d) => {
        if (!d.children) return;
        event.stopPropagation();
        zoom(d);
      })
      .on("keydown", (event, d) => {
        if ((event.key === "Enter" || event.key === " ") && d.children) {
          event.preventDefault();
          event.stopPropagation();
          zoom(d);
        } else if (event.key === "Escape" && focus !== root) {
          event.preventDefault();
          zoom(focus.parent || root);
        }
      });

    svg.on("click", (event) => {
      if (event.target === background.node()) zoom(root);
    });

    const zoomBehavior = d3Zoom()
      .scaleExtent([1, 8])
      .extent([
        [0, 0],
        [width, height],
      ])
      .on("start", () => svg.style("cursor", "grabbing"))
      .on("zoom", (event) => viewport.attr("transform", event.transform))
      .on("end", () => svg.style("cursor", "grab"));

    svg.call(zoomBehavior);

    zoomTo([root.x, root.y, root.r * 2]);
    updateUI();

    return () => {
      svg.interrupt();
      svg.on(".zoom", null);
      svg.remove();
    };
  });
</script>

<div bind:this={container} class="chart-wrapper"></div>

<style>
  .chart-wrapper :global(svg) {
    display: block;
    width: 100%;
    max-width: 100%;
    touch-action: none;
    cursor: grab;
  }

  .chart-wrapper :global(text) {
    fill: #0f172a;
    stroke: #ffffff;
    stroke-width: 3px;
    stroke-linejoin: round;
    paint-order: stroke;
    font-family: sans-serif;
    font-weight: 600;
  }

  .chart-wrapper :global(text.breadcrumb) {
    font-size: 14px;
    stroke-width: 3.5px;
  }

  .chart-wrapper :global(circle:focus) {
    outline: none;
  }

  .chart-wrapper :global(circle:focus-visible) {
    stroke: #0f172a;
    stroke-width: 3px;
  }
</style>