<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="qg1u8xbqi"/><path class="d59be9sai"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:gradient-diamond-duocolor" {...props}></Icon>
<style>
:global(.d59be9sai) {
  d: path("M3 5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2Z");
}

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

</style>
