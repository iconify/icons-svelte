<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="bqaxicp4c"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:windows-10" {...props}></Icon>
<style>
:global(.bqaxicp4c) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M42.464 42.5L5.536 37.386V10.614L42.464 5.5zM5.536 23.549h36.928M20.439 39.45V8.563");
}

</style>
