<!-- code largely from https://observablehq.com/@d3/zoomable-circle-packing -->
<script>
  import { hierarchy, pack } from "d3-hierarchy";
  import { select } from "d3-selection";
  import { interpolateZoom } from "d3-interpolate";
  import { scaleOrdinal } from "d3-scale";
  import { schemeTableau10 } from "d3-scale-chromatic";
  import { zoom as d3Zoom, zoomIdentity } from "d3-zoom";
  import "d3-transition";

  let { data, width = 800, height = 800, duration = 750 } = $props();

  let container;

  $effect(() => {
    if (!container || !data) return;

    // build from root
    const root = pack().size([width, height]).padding(3)(
      hierarchy(data)
        .sum((d) => d.value || 0)
        .sort((a, b) => b.value - a.value),
    );

    // colors based on first-level categories
    const color = scaleOrdinal(schemeTableau10);

    root.children?.forEach((d) => color(d.data.name));

    root.each((d) => {
      let ancestor = d;

      while (ancestor.depth > 1) {
        ancestor = ancestor.parent;
      }

      d.categoryColor = d.depth === 0 ? "#334155" : color(ancestor.data.name);
    });

    let focus = root;
    let view;
    let hoveredNode = null;
    let userScale = 1;

    // SVG
    const svg = select(container)
      .append("svg")
      .attr("viewBox", `0 0 ${width} ${height}`)
      .attr("width", "100%")
      .style("display", "block")
      .style("max-width", "100%")
      .style("touch-action", "none")
      .style("cursor", "grab");

    // Background
    const background = svg
      .append("rect")
      .attr("width", width)
      .attr("height", height)
      .attr("fill", "transparent");

    // Main viewport: D3 zoom transforms this group
    const viewport = svg.append("g");

    // Circles
    const circles = viewport
      .append("g")
      .selectAll("circle")
      .data(root.descendants().slice(1))
      .join("circle")
      .attr("fill", (d) => d.categoryColor)
      .attr("fill-opacity", (d) => (d.children ? 0.9 : 0.65))
      .attr("stroke", "#ffffff")
      .attr("stroke-width", 1.5)
      .style("cursor", (d) => (d.children ? "pointer" : "default"));

    // Labels
    const labels = viewport
      .append("g")
      .attr("text-anchor", "middle")
      .style("pointer-events", "none")
      .style("font-family", "sans-serif")
      .selectAll("text")
      .data(root.descendants())
      .join("text")
      .attr("fill", "#111827")
      .attr("stroke", "none")
      .style("font-weight", "600")
      .style("opacity", 0)
      .text((d) => d.data.name);

    function isVisible(d) {
      if (d === root) return false;

      const k = (width / view[2]) * userScale;
      const radius = d.r * k;
      const textWidth = d.data.name.length * 7;

      // if root focus, see first level categories
      if (d.depth === 1) {
        return focus === root;
      }

      // show leaf on hover
      if (!d.children && d === hoveredNode) {
        return true;
      }

      // don't show parent
      if (d.parent !== focus) return false;

      // leaf labels - show when sufficiently zoomed in
      if (!d.children) {
        return radius > 40 && radius * 5 > textWidth;
      }

      // if it fits, then show
      return radius > 25 && radius * 2 > textWidth;
    }

    function updateLabels() {
      labels.style("opacity", (d) => (isVisible(d) ? 1 : 0));
    }

    // scale circles and labels
    function zoomTo(v) {
      const k = width / v[2];

      view = v;

      circles
        .attr(
          "transform",
          (d) =>
            `translate(${(d.x - v[0]) * k + width / 2},${(d.y - v[1]) * k + height / 2})`,
        )
        .attr("r", (d) => d.r * k);

      labels
        .attr(
          "transform",
          (d) =>
            `translate(${(d.x - v[0]) * k + width / 2},${(d.y - v[1]) * k + height / 2})`,
        )
        .style("font-size", `${Math.max(10, Math.min(12 * k, 24))}px`);

      updateLabels();
    }

    // zoom
    function zoom(target) {
      if (focus === target) return;

      focus = target;
      hoveredNode = null;

      svg.interrupt();

      const transition = svg
        .transition()
        .duration(duration)
        .tween("zoom", () => {
          const i = interpolateZoom(view, [target.x, target.y, target.r * 2]);

          return (t) => zoomTo(i(t));
        });

      transition.on("end", updateLabels);
    }

    circles
      .on("mouseover", (event, d) => {
        if (!d.children) {
          hoveredNode = d;
          updateLabels();
        }
      })
      .on("mouseout", (event, d) => {
        if (hoveredNode === d) {
          hoveredNode = null;
          updateLabels();
        }
      })
      .on("click", (event, d) => {
        if (d.children) {
          event.stopPropagation();
          zoom(d);
        }
      });

    svg.on("click", (event) => {
      if (event.target === background.node()) {
        zoom(root);
      }
    });

    const zoomBehavior = d3Zoom()
      .scaleExtent([1, 8])
      .extent([
        [0, 0],
        [width, height],
      ])
      .on("start", () => {
        svg.style("cursor", "grabbing");
      })
      .on("zoom", (event) => {
        viewport.attr("transform", event.transform);
        userScale = event.transform.k;
        updateLabels();
      })
      .on("end", () => {
        svg.style("cursor", "grab");
      });

    svg.call(zoomBehavior);

    zoomTo([root.x, root.y, root.r * 2]);

    updateLabels();

    // cleanup
    return () => {
      svg.interrupt();
      svg.on(".zoom", null);
      svg.selectAll("*").interrupt();
      svg.remove();
    };
  });
</script>

<div bind:this={container}></div>
