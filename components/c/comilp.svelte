<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<rect class="ku7bkpb-v"/><path class="arwgmv2zc"/><path class="az_p5dbly"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:comilp" {...props}></Icon>
<style>
:global(.arwgmv2zc) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m12.944 39.5l20.556-2l5.36-17.699L26 8.5L7.5 19.181L8.657 23.5L4.5 26l4.943.431z");
}

:global(.az_p5dbly) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M19.5 29.25H27v-7.5h-7.5m20.52-4.26l3.48-.932m-4.98-1.417l2.32-2.32");
}

:global(.ku7bkpb-v) {
  width: 17px;
  height: 17px;
  x: 14.75px;
  y: 17px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 1.5px;
  ry: 1.5px;
}

</style>
