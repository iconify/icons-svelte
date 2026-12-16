<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="vzpjb9bmb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:actual" {...props}></Icon>
<style>
:global(.vzpjb9bmb) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M33.28 23.485L5.5 34.163zm8.832 18.788L24.93 5.727L8.756 41.67L42.5 28.38");
}

</style>
