<script>
  import ZoomableCircles from './ZoomableCircles.svelte';
  import { onMount } from 'svelte';

  // fetch the data!


  let data = $state(null);

  onMount(async () => {
    const response = await fetch('./visualizing-voca/tag_typology.json');
    data = await response.json();
  });
</script>

{#if data}
  <ZoomableCircles {data} width={800} height={800} />
{:else}
  <p>Loading tag typology...</p>
{/if}