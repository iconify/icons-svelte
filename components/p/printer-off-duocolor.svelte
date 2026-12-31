<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="vd3h4sbil"/><path class="l5zfczb1p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:printer-off-duocolor" {...props}></Icon>
<style>
:global(.l5zfczb1p) {
  d: path("M6 17H5a2 2 0 0 1-2-2V9a2 2 0 0 1 2-2h2m6 0h6a2 2 0 0 1 2 2v6M9 3h7a2 2 0 0 1 2 2v2");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.vd3h4sbil) {
  stroke-opacity: 0.4;
  d: path("M18 18v1a2 2 0 0 1-2 2H8a2 2 0 0 1-2-2v-2a2 2 0 0 1 2-2h7M2 2l20 20");
}

</style>
