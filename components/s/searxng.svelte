<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="iasr-7wcw"/><circle class="z97s58bjx"/><circle class="byzhlib5u"/><path class="wfov5b5ey"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:searxng" {...props}></Icon>
<style>
:global(.byzhlib5u) {
  cx: 20px;
  cy: 20px;
  r: 10.5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.iasr-7wcw) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m32.5 27.5l10 10l-5 5l-10-10");
}

:global(.wfov5b5ey) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M16.746 12.692a8 8 0 0 1 10.981 9.379");
}

:global(.z97s58bjx) {
  cx: 20px;
  cy: 20px;
  r: 14.5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

</style>
