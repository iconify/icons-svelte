<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="i2fvgcbrl"/><path class="e4tcg9b8i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:cabin-alt-duotone" {...props}></Icon>
<style>
:global(.e4tcg9b8i) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m3 11l7.671-6.819a2 2 0 0 1 2.658 0L21 11m-2-1.778V19a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V9.222m12-1.778V3M5 11h14m-9 10v-4a1 1 0 0 1 1-1h2a1 1 0 0 1 1 1v4");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.i2fvgcbrl) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m21 11l-.013.015L19 9.249V19a2 2 0 0 1-2 2H7a2 2 0 0 1-2-2V9.249l-1.987 1.766L3 11l7.671-6.819a2 2 0 0 1 2.658 0Z");
}

</style>
