<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ex1dxdb0h"/><path class="znwdbbb2e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:server-warning-corner-duotone-sharp" {...props}></Icon>
<style>
:global(.ex1dxdb0h) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M21 10H3V4h18Zm-7 5v5H3v-6h11.12a4 4 0 0 0-.12 1");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.znwdbbb2e) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 4h18v6H3zm11 16H3v-6h11M7 7zm0 10zm11-2v3m0 3h.01");
}

</style>
