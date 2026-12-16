<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="qnajt0b5h"/><circle class="cpk0fnbgt"/><ellipse class="ii-omexch"/><ellipse class="h9q_zwbij"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:shijima" {...props}></Icon>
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

:global(.h9q_zwbij) {
  cx: 35.057px;
  cy: 32.078px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 1.22px;
  ry: 4.079px;
}

:global(.ii-omexch) {
  cx: 10.894px;
  cy: 32.078px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 1.22px;
  ry: 4.079px;
}

:global(.qnajt0b5h) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M2.72 27.05C7.64 20.7 15.34 16.62 24 16.62s16.36 4.08 21.28 10.43");
}

</style>
