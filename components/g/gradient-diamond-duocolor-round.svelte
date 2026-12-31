<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="qg1u8xbqi"/><path class="zxk7_zbjo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:gradient-diamond-duocolor-round" {...props}></Icon>
<style>
:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.qg1u8xbqi) {
  stroke-opacity: 0.4;
  d: path("m14 9l2.293 2.293a1 1 0 0 1 0 1.414l-3.586 3.586a1 1 0 0 1-1.414 0l-3.586-3.586a1 1 0 0 1 0-1.414l3.586-3.586a1 1 0 0 1 1.414 0z");
}

:global(.zxk7_zbjo) {
  d: path("M3 7a4 4 0 0 1 4-4h10a4 4 0 0 1 4 4v10a4 4 0 0 1-4 4H7a4 4 0 0 1-4-4Z");
}

</style>
