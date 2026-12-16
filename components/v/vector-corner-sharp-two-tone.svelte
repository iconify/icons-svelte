<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="ek_nj5c7u"/><path class="xwo_mmb6x"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:vector-corner-sharp-two-tone" {...props}></Icon>
<style>
:global(.ek_nj5c7u) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M9 4L15 4C15.5523 4 16 4.4477 16 5L16 11C16 11.5523 15.5523 12 15 12L9 12C8.4477 12 8 11.5523 8 11L8 5C8 4.4477 8.4477 4 9 4Z");
  stroke: none;
}

:global(.gp_8x1bzb) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.xwo_mmb6x) {
  d: path("M9 5L15 5L15 11L9 11L9 5ZM9 10L1.7933 19.3912M15 10L22.2067 19.3912");
}

</style>
