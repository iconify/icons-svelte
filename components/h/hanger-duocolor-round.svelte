<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="n6pgqo31s"/><path class="pbusc4bbw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:hanger-duocolor-round" {...props}></Icon>
<style>
:global(.n6pgqo31s) {
  stroke-opacity: 0.4;
  d: path("M9 7a3 3 0 0 1 6 0c0 2.5-3 2.5-3 5");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.pbusc4bbw) {
  d: path("m12 12l6.888 2.134A3 3 0 0 1 18 20H6a3 3 0 0 1-.888-5.866Z");
}

</style>
