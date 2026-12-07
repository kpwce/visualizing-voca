
<script>
  import { hierarchy, pack } from 'd3-hierarchy';
  import { select } from 'd3-selection';
  import { interpolateZoom } from 'd3-interpolate';
  import { scaleOrdinal } from 'd3-scale';
  import { schemeTableau10 } from 'd3-scale-chromatic';
  import 'd3-transition';

  let {
    data,
    width = 800,
    height = 800,
    duration = 750
  } = $props();

  let container;

  $effect(() => {
    if (!container || !data) return;

    const color = scaleOrdinal(schemeTableau10);

    const root = pack()
      .size([width, height])
      .padding(3)(
        hierarchy(data)
          .sum(d => d.value || 0)
          .sort((a, b) => b.value - a.value)
      );

    // Assign colors based on first-level categories
    root.each(d => {
      let node = d;

      while (node.depth > 1) {
        node = node.parent;
      }

      d.categoryColor =
        d.depth === 0 ? '#334155' : color(node.data.name);
    });

    let focus = root;
    let view;

    const svg = select(container)
      .append('svg')
      .attr('viewBox', `0 0 ${width} ${height}`)
      .attr('width', '100%')
      .style('display', 'block')
      .style('max-width', '100%');

    // Circles
    const circle = svg.append('g')
      .selectAll('circle')
      .data(root.descendants())
      .join('circle')
      .attr('fill', d => d.categoryColor)
      .attr('fill-opacity', d =>
        d.depth === 0 ? 0 : d.children ? 0.9 : 0.65
      )
      .attr('stroke', '#ffffff')
      .attr('stroke-width', 1.5)
      .style('cursor', d =>
        d.children ? 'pointer' : 'default'
      )
      .on('mouseover', (event, d) => {
        if (!d.children) {
          label
            .filter(node => node === d)
            .interrupt()
            .transition()
            .duration(150)
            .style('opacity', 1);
        }
      })
      .on('mouseout', (event, d) => {
        if (!d.children) {
          label
            .filter(node => node === d)
            .interrupt()
            .transition()
            .duration(150)
            .style('opacity', labelOpacity(d));
        }
      })
      .on('click', (event, d) => {
        if (focus !== d && d.children) {
          zoom(d);
          event.stopPropagation();
        }
      });

    // Labels for all hierarchy levels
    const label = svg.append('g')
      .style('font', '12px sans-serif')
      .attr('text-anchor', 'middle')
      .style('pointer-events', 'none')
      .selectAll('text')
      .data(root.descendants())
      .join('text')
      .attr('fill', '#ffffff')
      .attr('stroke', '#1e293b')
      .attr('stroke-width', 0.5)
      .attr('paint-order', 'stroke')
      .style('opacity', 0)
      .text(d => d.data.name);

    // Decide which labels should be visible
    function labelOpacity(d) {
      const k = width / view[2];
      const radius = d.r * k;

      // Root label
      if (d === root) return 1;

      // Leaf nodes: hide unless sufficiently zoomed in
      if (!d.children) {
        return radius > 45 &&
          radius > 12 * d.data.name.length ? 1 : 0;
      }

      // Parent and intermediate categories
      return radius > 25 &&
        radius > 8 * d.data.name.length ? 1 : 0;
    }

    // Initial view
    zoomTo([root.x, root.y, root.r * 2]);

    label.style('opacity', labelOpacity);

    function zoomTo(v) {
      const k = width / v[2];

      view = v;

      circle
        .attr('transform', d =>
          `translate(${(d.x - v[0]) * k + width / 2},${(d.y - v[1]) * k + height / 2})`
        )
        .attr('r', d => d.r * k);

      label
        .attr('transform', d =>
          `translate(${(d.x - v[0]) * k + width / 2},${(d.y - v[1]) * k + height / 2})`
        )
        .style('font-size', `${Math.max(10, Math.min(12 * k, 24))}px`);
    }

    function zoom(target) {
      focus = target;

      const transition = svg
        .transition()
        .duration(duration)
        .tween('zoom', () => {
          const i = interpolateZoom(
            view,
            [target.x, target.y, target.r * 2]
          );

          return t => zoomTo(i(t));
        });

      label
        .interrupt()
        .transition(transition)
        .style('opacity', labelOpacity);
    }

    // Click background to return to root
    svg.on('click', () => zoom(root));

    // Cleanup
    return () => {
      svg.interrupt();
      svg.selectAll('*').interrupt();
      svg.remove();
    };
  });
</script>

<div bind:this={container}></div>
