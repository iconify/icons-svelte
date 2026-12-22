<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="cx3-qccxx"/><path class="f05wp9brf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:building-tree-duocolor-sharp" {...props}></Icon>
<style>
:global(.cx3-qccxx) {
  stroke-opacity: 0.4;
  d: path("M17 11v3a2 2 0 1 0 4 0v-3a2 2 0 1 0-4 0m2 5v4");
}

:global(.f05wp9brf) {
  d: path("M3 20h18M3 20V4h10v16M7 8h2m-2 4h2m-1 4v4");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
