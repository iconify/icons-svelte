<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="tjshu4bni"/><path class="m95y-4bom"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:koan" {...props}></Icon>
<style>
:global(.m95y-4bom) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M9.828 28.837c5.061-9.695 12.965-16.694 19.914-22.96M9.828 28.837c10.957-.953 21.834.054 32.672 1.962");
}

:global(.tjshu4bni) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m5.5 17.96l.358 1.823l9.792 22.34");
}

</style>
