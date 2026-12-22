<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="palwwpbqi"/><path class="u_nv12bdv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:file-lock-corner-duocolor-sharp" {...props}></Icon>
<style>
:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.palwwpbqi) {
  stroke-opacity: 0.4;
  d: path("M15 17h6v4h-6Zm1 0v-1a2 2 0 1 1 4 0v1");
}

:global(.u_nv12bdv) {
  d: path("M13 3H5v18h6m2-18l6 6m-6-6v6h6");
}

</style>
