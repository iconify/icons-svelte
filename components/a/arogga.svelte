<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<circle class="ortcdgaft"/><path class="rla2nbcnk"/><circle class="f6h74jbxv"/><path class="lvn29dbxc"/><circle class="l-m60sb2y"/><path class="t37cr-npr"/><circle class="dypfy914p"/><path class="ghgg5ubxj"/><circle class="nriakvgyl"/><path class="h84hktnng"/><circle class="cpk0fnbgt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:arogga" {...props}></Icon>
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

:global(.dypfy914p) {
  cx: 32.568px;
  cy: 23.496px;
  r: 2.461px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.f6h74jbxv) {
  cx: 19.169px;
  cy: 23.496px;
  r: 2.917px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.ghgg5ubxj) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M35.029 21.035v6.654q0 1.732-1.823 1.732h-1.368");
}

:global(.h84hktnng) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M41.5 21.035v4.922");
}

:global(.l-m60sb2y) {
  cx: 26.096px;
  cy: 23.496px;
  r: 2.461px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.lvn29dbxc) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M19.17 22.038v2.917m-1.46-1.459h2.918");
}

:global(.nriakvgyl) {
  cx: 39.039px;
  cy: 23.496px;
  r: 2.461px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.ortcdgaft) {
  cx: 8.961px;
  cy: 23.496px;
  r: 2.461px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.rla2nbcnk) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M11.422 21.035v4.922m1.549-4.922v4.922m0-2.46q.182-2.462 2.279-2.462");
}

:global(.t37cr-npr) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M28.557 21.035v6.654q0 1.732-1.823 1.732h-1.367");
}

</style>
