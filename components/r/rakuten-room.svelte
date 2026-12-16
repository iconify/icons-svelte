<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<circle class="wqcvn_b1n"/><circle class="qew2gucmv"/><path class="xkme0k8ef"/><path class="ucskmcb5f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:rakuten-room" {...props}></Icon>
<style>
:global(.qew2gucmv) {
  cx: 28.75px;
  cy: 24px;
  r: 5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.ucskmcb5f) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M4.5 29V19h3a3 3 0 1 1 0 6h-3M34 19l4.75 6l4.75-6v10");
}

:global(.wqcvn_b1n) {
  cx: 18.75px;
  cy: 24px;
  r: 5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.xkme0k8ef) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M6 25c1.785 3.093 3.991 4 5.428 4s2-.5 2-.5");
}

</style>
