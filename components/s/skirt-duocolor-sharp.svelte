<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="afx-xwb1q"/><path class="y0p378s_e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:skirt-duocolor-sharp" {...props}></Icon>
<style>
:global(.afx-xwb1q) {
  stroke-opacity: 0.4;
  d: path("M7 8V4h10v4M7 8h10");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.y0p378s_e) {
  d: path("m17 8l4 12H3L7 8m3 0L9 20m5-12l1 12");
}

</style>
