<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="ddck8qbwu"/><path class="mnd4yfbul"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:folder-link-corner-duocolor-sharp" {...props}></Icon>
<style>
:global(.ddck8qbwu) {
  stroke-opacity: 0.4;
  d: path("M15 21a3 3 0 0 1 0-6m3 0a3 3 0 0 1 0 6m-3-3h3");
}

:global(.mnd4yfbul) {
  d: path("M8.071 20H3V4h7l2 2h9v5.291");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
