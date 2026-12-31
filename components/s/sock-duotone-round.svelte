<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="h99a_y9iq"/><path class="wdgjdq_tu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:sock-duotone-round" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.h99a_y9iq) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M13 5v2.343a4 4 0 0 0 1.172 2.829L17 13c3.994 4.006-1.994 9.994-6 6l-4.828-4.828A4 4 0 0 1 5 11.343V5a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2");
}

:global(.wdgjdq_tu) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13 7v.343a4 4 0 0 0 1.172 2.829L17 13c4 4-2 10-6 6l-4.828-4.828A4 4 0 0 1 5 11.343V7m0 0V5a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2Z");
}

</style>
