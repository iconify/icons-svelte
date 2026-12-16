<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<rect class="h-kyzsbrw"/><rect class="yah4o-bbm"/><rect class="v_7ku9rdh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:uniflow-online" {...props}></Icon>
<style>
:global(.h-kyzsbrw) {
  width: 22px;
  height: 22px;
  x: 5.5px;
  y: 5.5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 4px;
  ry: 4px;
}

:global(.v_7ku9rdh) {
  width: 22px;
  height: 22px;
  x: 9.5px;
  y: 20.5px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 4px;
  ry: 4px;
}

:global(.yah4o-bbm) {
  width: 22px;
  height: 22px;
  x: 20.5px;
  y: 13.046px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 4px;
  ry: 4px;
}

</style>
