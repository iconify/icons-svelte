<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<circle class="i649albmp"/><circle class="v5qelgj0v"/><circle class="r0poxm9jq"/><circle class="yz6bblbti"/><circle class="uzc2klblq"/><circle class="jil0e-b5c"/><circle class="lhdffmicv"/><path class="ltlpcsb_q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:headscale" {...props}></Icon>
<style>
:global(.i649albmp) {
  cx: 8.25px;
  cy: 24px;
  r: 4px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.jil0e-b5c) {
  cx: 18.75px;
  cy: 22.5px;
  r: 0.75px;
  fill: currentColor;
}

:global(.lhdffmicv) {
  cx: 18.75px;
  cy: 26px;
  r: 0.75px;
  fill: currentColor;
}

:global(.ltlpcsb_q) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M41.75 18.5h2v11h-2m-18 0h-2v-11h2");
}

:global(.r0poxm9jq) {
  cx: 37.75px;
  cy: 24px;
  r: 4px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.uzc2klblq) {
  cx: 15.25px;
  cy: 26px;
  r: 0.75px;
  fill: currentColor;
}

:global(.v5qelgj0v) {
  cx: 27.75px;
  cy: 24px;
  r: 4px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.yz6bblbti) {
  cx: 15.25px;
  cy: 22.5px;
  r: 0.75px;
  fill: currentColor;
}

</style>
