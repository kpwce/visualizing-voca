<script>
  import { onMount } from 'svelte';

  let canvas;

  onMount(() => {
    const ctx = canvas.getContext('2d');
    let animationFrameId;
    let isDestroyed = false;

    function handleResize() {
      if (!canvas) return;
      // Only wipe/resize if the width actually changed (ignores mobile address bar scroll)
      if (canvas.width !== canvas.clientWidth) {
        canvas.width = canvas.clientWidth;
        canvas.height = canvas.clientHeight;
      }
    }

    handleResize();
    window.addEventListener('resize', handleResize);

    async function init() {
      try {
        const response = await fetch('./visualizing-voca/visualization_data/reading_tag_counts.json');
        const countsDict = await response.json();
        if (isDestroyed) return;

        const maxFreq = Math.max(...Object.values(countsDict));
        ctx.font = '18px serif';

        const words = Object.entries(countsDict).map(([text, freq]) => ({
          text,
          width: ctx.measureText(text).width, // Measure ONCE here instead of every frame
          brightness: 0.2 + (freq / maxFreq) * 0.8,
          x: Math.random() * canvas.width,
          y: Math.random() * canvas.height,
          speed: 0.1 + Math.random(),
        }));

        function loop() {
          if (isDestroyed) return;

          ctx.clearRect(0, 0, canvas.width, canvas.height);
          ctx.font = '18px serif';

          for (const w of words) {
            w.x -= w.speed;
            if (w.x < -w.width) w.x = canvas.width;

            ctx.fillStyle = `rgba(255, 255, 255, ${w.brightness})`;
            ctx.fillText(w.text, w.x, w.y);
          }

          animationFrameId = requestAnimationFrame(loop);
        }

        loop();
      } catch (error) {
        console.error("Tags didn't load: ", error);
      }
    }

    init();

    return () => {
      isDestroyed = true;
      window.removeEventListener('resize', handleResize);
      cancelAnimationFrame(animationFrameId);
    };
  });
</script>

<canvas bind:this={canvas} id="animated-tags"></canvas>

<style>
  canvas {
    grid-area: 1 / 1;
    display: block;
    width: 100%;
    height: 100%;
    background: black;
    pointer-events: none;
    z-index: 0;
  }
</style>