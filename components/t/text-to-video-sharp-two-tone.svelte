<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="ofbjtcgyv"/><path class="f_of1cj-q"/><path class="kqg2s64li"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:text-to-video-sharp-two-tone" {...props}></Icon>
<style>
:global(.f_of1cj-q) {
  d: path("M2 5L2 2L8 2L8 5M5 2L5 10M2.5 9L7.5 9M11 5L22 5L22 22L5 22L5 12");
}

:global(.gp_8x1bzb) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.kqg2s64li) {
  fill: currentColor;
  d: path("M11 10.9L16 13.5L11 16.1L11 10.9Z");
  stroke: none;
}

:global(.ofbjtcgyv) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M11 4L22 4C22.5523 4 23 4.4477 23 5L23 22C23 22.5523 22.5523 23 22 23L5 23C4.4477 23 4 22.5523 4 22L4 12L8.33 12L11 9.33L11 4Z");
  stroke: none;
}

</style>
