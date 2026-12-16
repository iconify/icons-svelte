<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="noxd7t5yf"/><path class="hqq7ki3mk"/><path class="pzvjwjbfc"/><circle class="xtg29ebag"/><circle class="vhkc2cgjx"/><path class="c2z_jubls"/><circle class="aick6ub8y"/><circle class="r5f4sro2l"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:denwa-relay-service" {...props}></Icon>
<style>
:global(.aick6ub8y) {
  cx: 32.932px;
  cy: 14.585px;
  r: 0.75px;
  fill: currentColor;
}

:global(.c2z_jubls) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M15.383 17.522c-.58.657-1.375 1.313-2.815 1.313s-2.234-.656-2.814-1.313m28.493 0c-.58.657-1.375 1.313-2.815 1.313s-2.234-.656-2.814-1.313");
}

:global(.hqq7ki3mk) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m24 14.393l6.953 6.953A1.877 1.877 0 0 1 28.298 24m-5.689-5.688l9.798 9.797a1.877 1.877 0 0 1-2.655 2.655m-6.637-6.636l6.637 6.637a1.877 1.877 0 0 1-2.655 2.654m-6.637-6.636l6.637 6.637a1.877 1.877 0 0 1-2.655 2.654");
}

:global(.noxd7t5yf) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M25.896 39.045a2.676 2.676 0 0 1-3.793 0L7.25 24.19a9.386 9.386 0 0 1 0-13.274a9.386 9.386 0 0 1 13.274 0L24 14.393l3.477-3.476a9.386 9.386 0 0 1 13.274 0a9.386 9.386 0 0 1 0 13.274z");
}

:global(.pzvjwjbfc) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m17.805 29.437l6.637 6.637a1.877 1.877 0 0 1-2.655 2.655");
}

:global(.r5f4sro2l) {
  cx: 37.932px;
  cy: 14.585px;
  r: 0.75px;
  fill: currentColor;
}

:global(.vhkc2cgjx) {
  cx: 15.068px;
  cy: 14.585px;
  r: 0.75px;
  fill: currentColor;
}

:global(.xtg29ebag) {
  cx: 10.068px;
  cy: 14.585px;
  r: 0.75px;
  fill: currentColor;
}

</style>
