<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="kdk_x5bga"/><circle class="ui1zimbxa"/><circle class="hkeaa4oxn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:smartrss" {...props}></Icon>
<style>
:global(.hkeaa4oxn) {
  cx: 10px;
  cy: 38px;
  r: 5.5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.kdk_x5bga) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M9.028 28.012a15.5 15.5 0 1 1 10.96 10.96l-1.553 5.796A21.5 21.5 0 1 0 3.233 29.565z");
}

:global(.ui1zimbxa) {
  cx: 24px;
  cy: 24px;
  r: 10.5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

</style>
