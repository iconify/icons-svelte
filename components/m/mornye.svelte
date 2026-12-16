<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="mjajxqb4m"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:mornye" {...props}></Icon>
<style>
:global(.mjajxqb4m) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M12.736 31.907L24 43.17l11.264-11.263M24 43.17v-39M10.757 23.72V12.068M37.243 23.72V12.068");
}

</style>
