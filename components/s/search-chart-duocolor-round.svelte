<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="h9mw2m96e"/><path class="vy7vn8b1q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:search-chart-duocolor-round" {...props}></Icon>
<style>
:global(.h9mw2m96e) {
  stroke-opacity: 0.4;
  d: path("m7 12l1.293-1.293a1 1 0 0 1 1.414 0l.586.586a.72.72 0 0 0 1.154-.187L13 8");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.vy7vn8b1q) {
  d: path("M3 10a7 7 0 1 0 14 0a7 7 0 0 0-14 0m12 5l6 6");
}

</style>
