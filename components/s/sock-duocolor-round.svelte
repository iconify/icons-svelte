<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="sxcvfjbgw"/><path class="a435cff4t"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:sock-duocolor-round" {...props}></Icon>
<style>
:global(.a435cff4t) {
  d: path("M13 7v.343a4 4 0 0 0 1.172 2.829L17 13c4 4-2 10-6 6l-4.828-4.828A4 4 0 0 1 5 11.343V7");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.sxcvfjbgw) {
  stroke-opacity: 0.4;
  d: path("M5 7V5a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2Z");
}

</style>
