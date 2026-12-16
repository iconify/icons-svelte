<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<circle class="cpk0fnbgt"/><circle class="hn0rcny_e"/><circle class="j2oz-wb1x"/><path class="s7qvreb8a"/><path class="hkreo4bzt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:navidrome" {...props}></Icon>
<style>
:global(.cpk0fnbgt) {
  cx: 24px;
  cy: 24px;
  r: 21.5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.hkreo4bzt) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M7.86 20.515A16.5 16.5 0 0 1 24 7.446m16.139 19.93A16.5 16.5 0 0 1 24 40.445m-16.5-16.5q0-.432.023-.863m32.977.863q0 .432-.023.864");
}

:global(.hn0rcny_e) {
  cx: 24px;
  cy: 23.945px;
  r: 7.5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.j2oz-wb1x) {
  cx: 24px;
  cy: 23.945px;
  r: 2px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.s7qvreb8a) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M11.5 23.945c0-6.904 5.596-12.5 12.5-12.5m12.5 12.5c0 6.904-5.596 12.5-12.5 12.5");
}

</style>
