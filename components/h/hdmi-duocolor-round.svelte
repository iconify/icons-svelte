<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="zzutjwbbr"/><path class="j0falsb9f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:hdmi-duocolor-round" {...props}></Icon>
<style>
:global(.j0falsb9f) {
  d: path("M12 7h7a2 2 0 0 1 2 2v1.394a2 2 0 0 1-.336 1.11l-3.07 4.605A2 2 0 0 1 15.93 17H8.07a2 2 0 0 1-1.664-.89l-3.07-4.606A2 2 0 0 1 3 10.394V9a2 2 0 0 1 2-2z");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.zzutjwbbr) {
  stroke-opacity: 0.4;
  d: path("M8 11h8");
}

</style>
