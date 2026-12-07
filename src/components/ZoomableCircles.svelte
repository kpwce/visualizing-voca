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
    let view = [root.x, root.y, root.r * 2];
    let hoveredNode = null;
    let focusedNode = null;
    let userScale = 1;

    // SVG with accessible landmark role
    const svg = select(container)
      .append("svg")
      .attr("viewBox", `0 0 ${width} ${height}`)
      .attr("width", "100%")
      .attr("role", "img")
      .attr("aria-label", `Zoomable circle packing chart of ${data.name || "data"}`)
      .style("display", "block")
      .style("max-width", "100%")
      .style("touch-action", "none")
      .style("cursor", "grab");

    const background = svg
      .append("rect")
      .attr("width", width)
      .attr("height", height)
      .attr("fill", "transparent");

    const viewport = svg.append("g");

    // Circles (Interactive & Keyboard Accessible)
    const circles = viewport
      .append("g")
      .selectAll("circle")
      .data(root.descendants().slice(1))
      .join("circle")
      .attr("fill", (d) => d.categoryColor)
      .attr("fill-opacity", (d) => (d.children ? 0.85 : 0.65))
      .attr("stroke", "#ffffff")
      .attr("stroke-width", 1.5)
      .attr("tabindex", (d) => (d.parent === root ? "0" : "-1"))
      .attr("role", (d) => (d.children ? "button" : "graphics-symbol"))
      .attr("aria-label", (d) => {
        const val = d.value ? `, value ${d.value}` : "";
        const action = d.children ? ". Press Enter to zoom in" : "";
        return `${d.data.name}${val}${action}`;
      })
      .style("cursor", (d) => (d.children ? "pointer" : "default"));

    // Labels with high-contrast halo for WCAG compliance
    const labels = viewport
      .append("g")
      .attr("text-anchor", "middle")
      .attr("dy", "0.35em")
      .style("pointer-events", "none")
      .style("font-family", "sans-serif")
      .selectAll("text")
      .data(root.descendants())
      .join("text")
      .attr("fill", "#0f172a")
      .attr("stroke", "#ffffff")
      .attr("stroke-width", 3)
      .attr("stroke-linejoin", "round")
      .style("paint-order", "stroke")
      .style("font-weight", "600")
      .style("opacity", 0)
      .text((d) => d.data.name);

    // Calculate font size proportional to each circle's visual radius
    function getFontSize(d) {
      const k = width / view[2];
      const visualRadius = d.r * k * userScale;
      const charCount = Math.max(d.data.name.length, 4);

      // Fit ~85% of the circle's diameter across the character count (avg char width ~0.6em)
      const maxFitSize = (visualRadius * 1.7) / (charCount * 0.6);

      // Clamp visual size between 11px and 20px, then divide by userScale to counter SVG transform scaling
      const clampedVisualSize = Math.max(11, Math.min(maxFitSize, 20));
      return clampedVisualSize / userScale;
    }

    function isVisible(d) {
      if (d === root) return false;
      if (d === hoveredNode || d === focusedNode) return true;
      if (d.parent !== focus) return false;

      const k = width / view[2];
      const visualRadius = d.r * k * userScale;
      const minTextWidth = d.data.name.length * 6.5;

      // Show if the circle diameter can comfortably hold the minimum legible text
      return visualRadius * 1.8 >= minTextWidth && visualRadius > 16;
    }

    function updateLabels() {
      labels
        .style("opacity", (d) => (isVisible(d) ? 1 : 0))
        .style("font-size", (d) => `${getFontSize(d)}px`)
        .attr("stroke-width", 3 / userScale);
    }

    // Update keyboard focusability so tab order only hits active level
    function updateTabIndex() {
      circles.attr("tabindex", (d) => (d.parent === focus ? "0" : "-1"));
    }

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

      labels.attr(
        "transform",
        (d) =>
          `translate(${(d.x - v[0]) * k + width / 2},${(d.y - v[1]) * k + height / 2})`,
      );

      updateLabels();
    }

    function zoom(target) {
      if (focus === target) return;

      focus = target;
      hoveredNode = null;
      updateTabIndex();

      svg.interrupt();

      const transition = svg
        .transition()
        .duration(duration)
        .tween("zoom", () => {
          const i = interpolateZoom(view, [target.x, target.y, target.r * 2]);
          return (t) => zoomTo(i(t));
        });

      transition.on("end", () => {
        updateLabels();
        // Move focus to first child of newly zoomed group for keyboard users
        const firstChild = circles.filter((d) => d.parent === focus).node();
        if (firstChild && document.activeElement?.tagName === "circle") {
          firstChild.focus();
        }
      });
    }

    circles
      .on("mouseover", (event, d) => {
        hoveredNode = d;
        updateLabels();
      })
      .on("mouseout", (event, d) => {
        if (hoveredNode === d) {
          hoveredNode = null;
          updateLabels();
        }
      })
      .on("focus", (event, d) => {
        focusedNode = d;
        updateLabels();
      })
      .on("blur", (event, d) => {
        if (focusedNode === d) {
          focusedNode = null;
          updateLabels();
        }
      })
      .on("click", (event, d) => {
        if (d.children) {
          event.stopPropagation();
          zoom(d);
        }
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
      .on("start", () => svg.style("cursor", "grabbing"))
      .on("zoom", (event) => {
        viewport.attr("transform", event.transform);
        userScale = event.transform.k;
        updateLabels();
      })
      .on("end", () => svg.style("cursor", "grab"));

    svg.call(zoomBehavior);

    zoomTo([root.x, root.y, root.r * 2]);

    return () => {
      svg.interrupt();
      svg.on(".zoom", null);
      svg.selectAll("*").interrupt();
      svg.remove();
    };
  });
</script>

<div bind:this={container} class="chart-wrapper"></div>
<style>
  .chart-wrapper :global(circle:focus) {
    outline: none;
  }

  .chart-wrapper :global(circle:focus-visible) {
    stroke: #0f172a;
    stroke-width: 3px;
  }
</style>