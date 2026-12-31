<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="p-0st_mtl"/><path class="xbrvu8btg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:cherry-duocolor-round" {...props}></Icon>
<style>
:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.p-0st_mtl) {
  stroke-opacity: 0.4;
  d: path("M14 4C11 2.5 6 2.5 4 6c3 2 8 2 10-2m0 0c-2 4-7 6-7 11m7-11c0 4 3 6 3 11");
}

:global(.xbrvu8btg) {
  d: path("M4 18a3 3 0 1 0 6 0a3 3 0 0 0-6 0m10 0a3 3 0 1 0 6 0a3 3 0 0 0-6 0");
}

</style>
