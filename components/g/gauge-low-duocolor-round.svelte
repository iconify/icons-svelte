<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="fv6w3bj2o"/><path class="w-kv2jb1n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:gauge-low-duocolor-round" {...props}></Icon>
<style>
:global(.fv6w3bj2o) {
  stroke-opacity: 0.4;
  d: path("m12 13l-3 3");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.w-kv2jb1n) {
  d: path("M6 19a8.485 8.485 0 1 1 12 0");
}

</style>
