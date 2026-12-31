<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="rouzc1bxd"/><path class="q-tabk1sg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:piano-duotone-round" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.q-tabk1sg) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 9a6 6 0 0 1 6-6c5 0 4.5 7 9 7a3 3 0 0 1 3 3v4a4 4 0 0 1-4 4H7a4 4 0 0 1-4-4zm0 5h18M8 14v3m4-3v3m4-3v3");
}

:global(.rouzc1bxd) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 9a6 6 0 0 1 6-6c5 0 4.5 7 9 7a3 3 0 0 1 3 3v4a4 4 0 0 1-4 4H7a4 4 0 0 1-4-4Z");
}

</style>
