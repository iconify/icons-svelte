<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="iur1gcbzp"/><path class="m0ixc5omv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:hot-tub-duocolor" {...props}></Icon>
<style>
:global(.iur1gcbzp) {
  stroke-opacity: 0.4;
  d: path("M6 9q1.334-1.5 0-3t0-3m6 6q1.334-1.5 0-3t0-3m6 6q1.334-1.5 0-3t0-3");
}

:global(.m0ixc5omv) {
  d: path("M3 13h18M4 13v5a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2v-5M8 13v7m4-7v7m4-7v7");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
