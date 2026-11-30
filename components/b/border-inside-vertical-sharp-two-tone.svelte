<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="e0jarxbov"/><path class="y7huxpdrp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:border-inside-vertical-sharp-two-tone" {...props}></Icon>
<style>
:global(.e0jarxbov) {
  stroke-opacity: 0.4;
  d: path("M3 7L3 3L7 3M17 3L21 3L21 7M21 9.5L21 14.5M21 17L21 21L17 21M7 21L3 21L3 17M3 14.5L3 9.5M3 12L7 12M17 12L21 12");
}

:global(.gp_8x1bzb) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.y7huxpdrp) {
  d: path("M9.5 3L14.5 3M14.5 21L9.5 21M12 3L12 21");
}

</style>
