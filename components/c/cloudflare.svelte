<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="w3aafbcwa"/><path class="u0qujmonl"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:cloudflare" {...props}></Icon>
<style>
:global(.u0qujmonl) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M33.283 22.532c7 0 10 6 9 10m-9-10l-2.68 10m7.8-4.5h-22.62");
}

:global(.w3aafbcwa) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M42.283 32.532H5.833c-1-3.5.452-6 4.702-7c-.894-3.335 2.25-6.5 6.25-4c2-7.5 13.5-9 16.5 1");
}

</style>
