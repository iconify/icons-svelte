<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="d7vgsdb9c"/><path class="eeu4lid0s"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:vector-corner-sharp-fill" {...props}></Icon>
<style>
:global(.d7vgsdb9c) {
  fill: currentColor;
  d: path("M9 4L15 4C15.5523 4 16 4.4477 16 5L16 11C16 11.5523 15.5523 12 15 12L9 12C8.4477 12 8 11.5523 8 11L8 5C8 4.4477 8.4477 4 9 4Z");
  stroke: none;
}

:global(.eeu4lid0s) {
  d: path("M9 10L1.7933 19.3912M15 10L22.2067 19.3912");
}

:global(.gp_8x1bzb) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
