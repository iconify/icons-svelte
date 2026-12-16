<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<rect class="p-u1l0bsy"/><rect class="mrv-8vbps"/><rect class="aq6rw10sa"/><rect class="g97uvxysh"/><rect class="pdde9ac-o"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:baserow" {...props}></Icon>
<style>
:global(.aq6rw10sa) {
  width: 10px;
  height: 10px;
  x: 32.5px;
  y: 32.5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 2px;
  ry: 2px;
}

:global(.g97uvxysh) {
  width: 23.5px;
  height: 10px;
  x: 5.5px;
  y: 32.5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 2px;
  ry: 2px;
}

:global(.mrv-8vbps) {
  width: 23.5px;
  height: 10px;
  x: 19px;
  y: 5.5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 2px;
  ry: 2px;
}

:global(.p-u1l0bsy) {
  width: 10px;
  height: 10px;
  x: 5.5px;
  y: 5.5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 2px;
  ry: 2px;
}

:global(.pdde9ac-o) {
  width: 37px;
  height: 10px;
  x: 5.5px;
  y: 19px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 2px;
  ry: 2px;
}

</style>
