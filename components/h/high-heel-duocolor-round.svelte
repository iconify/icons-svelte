<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="pyv_rkbgm"/><path class="hbln-xbxy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:high-heel-duocolor-round" {...props}></Icon>
<style>
:global(.hbln-xbxy) {
  d: path("M3 4c3 5 7 8.5 12 10c3 .8 6 1 6 3a3 3 0 0 1-3 3h-4c-2.5-2.5-5-7-11-7Z");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.pyv_rkbgm) {
  stroke-opacity: 0.4;
  d: path("M3 13v7");
}

</style>
