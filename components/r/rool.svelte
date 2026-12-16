<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<circle class="w32l0pbri"/><path class="ml6g4ab0k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:rool" {...props}></Icon>
<style>
:global(.ml6g4ab0k) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M22.329 15.84a8.414 8.414 0 0 0-16.829 0v16.32a8.414 8.414 0 0 0 16.829 0z");
}

:global(.w32l0pbri) {
  cx: 34.086px;
  cy: 15.841px;
  r: 8.414px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

</style>
