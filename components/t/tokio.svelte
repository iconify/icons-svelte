<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="tukmy2udh"/><circle class="y_rlk5qtt"/><circle class="e5iz6abhx"/><circle class="mqeni9b-s"/><circle class="x0twvzaqg"/><circle class="gvcp8t3jd"/><circle class="wms1vbbss"/><circle class="vqogbbbht"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:tokio" {...props}></Icon>
<style>
:global(.e5iz6abhx) {
  cx: 11.88px;
  cy: 31px;
  r: 0.75px;
  fill: currentColor;
}

:global(.gvcp8t3jd) {
  cx: 36.12px;
  cy: 17px;
  r: 0.75px;
  fill: currentColor;
}

:global(.mqeni9b-s) {
  cx: 24px;
  cy: 38px;
  r: 0.75px;
  fill: currentColor;
}

:global(.tukmy2udh) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m29.3 27.06l4.995 2.884M24 30.12v5.768m-5.3-8.828l-4.995 2.884M18.7 20.94l-4.995-2.884M24 17.88v-5.768m5.3 8.828l4.995-2.884M27.04 29.26l6.925 11.99M20.96 29.26l-6.925 11.99M17.92 24H4.07m16.89-5.26L14.035 6.75M27.04 18.74l6.925-11.99M30.08 24h13.85m-13.94 0a5.987 5.987 0 1 1-11.974 0a5.987 5.987 0 0 1 11.974 0");
}

:global(.vqogbbbht) {
  cx: 24px;
  cy: 24px;
  r: 0.75px;
  fill: currentColor;
}

:global(.wms1vbbss) {
  cx: 24px;
  cy: 10px;
  r: 0.75px;
  fill: currentColor;
}

:global(.x0twvzaqg) {
  cx: 36.12px;
  cy: 31px;
  r: 0.75px;
  fill: currentColor;
}

:global(.y_rlk5qtt) {
  cx: 11.88px;
  cy: 17px;
  r: 0.75px;
  fill: currentColor;
}

</style>
