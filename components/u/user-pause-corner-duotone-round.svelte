<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="qx0eb7bzx"/><path class="dmt1-zbkj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:user-pause-corner-duotone-round" {...props}></Icon>
<style>
:global(.dmt1-zbkj) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M5 7a4 4 0 1 0 8 0a4 4 0 0 0-8 0M3 21a6 6 0 0 1 8.583-5.417M16 15v6m4-6v6");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.qx0eb7bzx) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M13 7a4 4 0 1 1-8 0a4 4 0 0 1 8 0m-1.707 9.555l.07.037l.069.038l.068.039l.5-.855V21H3a6 6 0 0 1 8.583-5.417l-.431.902l.071.035Z");
}

</style>
