<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="l3wl_8b9h"/><path class="a2jqnsblc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:bewcloud" {...props}></Icon>
<style>
:global(.a2jqnsblc) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M9.801 28.499c-1.367-1.367-1.347-3.563.02-4.93a3.5 3.5 0 0 1 4.95 0m-7.273 4.93h2.303");
}

:global(.l3wl_8b9h) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M7.498 34.499a3 3 0 0 1 0-6m0 6h28.5m-21.23-10.93a8 8 0 0 1 11.108-9.321c2.818 1.314 4.815 4.338 4.815 7.447m.007.004a7.5 7.5 0 1 1 5.303 12.803");
}

</style>
