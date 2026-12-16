<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<rect class="j3s9ivbxi"/><circle class="euy0rqjws"/><circle class="b_mst3ogd"/><circle class="x3xelebky"/><circle class="uvp6u6b3h"/><circle class="jjob48b0l"/><circle class="gz25fd7ea"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:embargo" {...props}></Icon>
<style>
:global(.b_mst3ogd) {
  cx: 16.685px;
  cy: 24px;
  r: 3.06px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.euy0rqjws) {
  cx: 16.685px;
  cy: 15.104px;
  r: 3.06px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.gz25fd7ea) {
  cx: 31.315px;
  cy: 32.896px;
  r: 3.06px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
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

:global(.jjob48b0l) {
  cx: 31.315px;
  cy: 24px;
  r: 3.06px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.uvp6u6b3h) {
  cx: 31.315px;
  cy: 15.104px;
  r: 3.06px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.x3xelebky) {
  cx: 16.685px;
  cy: 32.896px;
  r: 3.06px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

</style>
