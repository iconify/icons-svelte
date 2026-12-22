<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="g6odxsb0z"/><path class="m2vb55bra"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:building-5-duocolor-round" {...props}></Icon>
<style>
:global(.g6odxsb0z) {
  stroke-opacity: 0.4;
  d: path("M9 8h1m4 0h1m-6 4h1m4 0h1m-6 4h1m4 0h1");
}

:global(.m2vb55bra) {
  d: path("M3 21h18M5 21V7a4 4 0 0 1 4-4h6a4 4 0 0 1 4 4v14");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
