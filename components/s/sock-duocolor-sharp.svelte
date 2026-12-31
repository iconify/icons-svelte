<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="h7lfxbbpt"/><path class="hs4xa8bno"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:sock-duocolor-sharp" {...props}></Icon>
<style>
:global(.h7lfxbbpt) {
  stroke-opacity: 0.4;
  d: path("M5 7V3h8v4Z");
}

:global(.hs4xa8bno) {
  d: path("M13 7v2l4 4c4 4-2 10-6 6l-6-6V7");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
