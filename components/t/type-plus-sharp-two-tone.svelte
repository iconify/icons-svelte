<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="a49-7_b0m"/><path class="z9fxo3b7c"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:type-plus-sharp-two-tone" {...props}></Icon>
<style>
:global(.a49-7_b0m) {
  stroke-opacity: 0.4;
  d: path("M2 7L2 3L18 3L18 7M10 3L10 21M5 21L15 21");
}

:global(.gp_8x1bzb) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.z9fxo3b7c) {
  d: path("M19 13L19 21M15 17L23 17");
}

</style>
