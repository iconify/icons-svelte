<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="wfztb1bqh"/><path class="d3uwqnayu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:tag-off-duocolor-sharp" {...props}></Icon>
<style>
:global(.d3uwqnayu) {
  d: path("m8 16l-4-4V4h8l4 4m3 3l1 1l-8 8l-1-1M8 9a1 1 0 1 0 2 0a1 1 0 0 0-2 0");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.wfztb1bqh) {
  stroke-opacity: 0.4;
  d: path("M2 22L22 2");
}

</style>
