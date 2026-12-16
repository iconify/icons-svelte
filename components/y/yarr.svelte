<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<rect class="j3s9ivbxi"/><path class="h3xqu_b4s"/><circle class="mm7mopx6v"/><circle class="qkp0fk6oe"/><path class="pgkd1wbow"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:yarr" {...props}></Icon>
<style>
:global(.h3xqu_b4s) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M24 15.146v22");
}

:global(.j3s9ivbxi) {
  width: 37px;
  height: 37px;
  x: 5.5px;
  y: 5.5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 4px;
  ry: 4px;
}

:global(.mm7mopx6v) {
  cx: 24px;
  cy: 12.646px;
  r: 2.5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.pgkd1wbow) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M14 27.146h4m12 0h4m0 0a10 10 0 1 1-20 0");
}

:global(.qkp0fk6oe) {
  cx: 24px;
  cy: 12.646px;
  r: 0.75px;
  fill: currentColor;
}

</style>
