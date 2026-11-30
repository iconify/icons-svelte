<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="l9hvfpbio"/><path class="ka242nicf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:monitor-smartphone-sharp-two-tone" {...props}></Icon>
<style>
:global(.gp_8x1bzb) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.ka242nicf) {
  d: path("M13 14L2 14L2 2L18 2L18 7M10 14L10 18M7 18L13 18M16 10L22 10L22 22L16 22Z");
}

:global(.l9hvfpbio) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M16 9L22 9C22.5523 9 23 9.4477 23 10L23 22C23 22.5523 22.5523 23 22 23L16 23C15.4477 23 15 22.5523 15 22L15 10C15 9.4477 15.4477 9 16 9Z");
  stroke: none;
}

</style>
