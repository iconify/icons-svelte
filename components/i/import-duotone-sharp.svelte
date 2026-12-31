<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="t5bvtnb_w"/><path class="cvcsl-0li"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:import-duotone-sharp" {...props}></Icon>
<style>
:global(.cvcsl-0li) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M5 7H3v14h18V7h-2M9 12l3 3l3-3m-3 3V3");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.t5bvtnb_w) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 7h18v14H3Z");
}

</style>
