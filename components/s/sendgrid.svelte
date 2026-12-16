<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="kqvc4-_mb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:sendgrid" {...props}></Icon>
<style>
:global(.kqvc4-_mb) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M42 18v12H30M6 30V18h12m0 0h12v12H18zM30 6h12v12H30zM6 30h12v12H6zm12-12V6h12m0 24v12H18");
}

</style>
