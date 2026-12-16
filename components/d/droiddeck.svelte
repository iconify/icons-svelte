<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="goaatzjrl"/><circle class="t7d69jkvi"/><path class="r89e4rg0i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:droiddeck" {...props}></Icon>
<style>
:global(.goaatzjrl) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M9.71 6.965h13.888c9.16 0 16.598 7.437 16.598 16.598v.56c0 9.161-7.437 16.599-16.598 16.599H9.71z");
}

:global(.r89e4rg0i) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M24 14.197V6.965m0 26.838v6.919");
}

:global(.t7d69jkvi) {
  cx: 24px;
  cy: 24px;
  r: 9.803px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

</style>
