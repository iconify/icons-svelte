<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="bciwsbclk"/><path class="n9izhqbof"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:borg" {...props}></Icon>
<style>
:global(.bciwsbclk) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M5.5 5.5v37H18v-37zm14.5 0h15.5l7 7v8L39 24l3.5 3.5v8l-7 7H20");
}

:global(.n9izhqbof) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M20 5.5v7h9.5v8H20v7h9.5v8H20v7");
}

</style>
