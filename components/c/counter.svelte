<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="b21j2xbed"/><path class="imkg88fpq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:counter" {...props}></Icon>
<style>
:global(.b21j2xbed) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M25.497 8.5A17 17 0 1 1 8.502 25.495h17z");
}

:global(.imkg88fpq) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M22.497 22.5c-9.389 0-17-7.611-17-17h17z");
}

</style>
