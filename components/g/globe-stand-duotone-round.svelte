<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="vw1-pbbmy"/><path class="ojolnsbdd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:globe-stand-duotone-round" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.ojolnsbdd) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M7 9a4 4 0 1 0 8 0a4 4 0 0 0-8 0m9.657-5.657A8 8 0 1 1 5.343 14.657M11 17v4m-4 0h8");
}

:global(.vw1-pbbmy) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M7 9a4 4 0 1 1 8 0a4 4 0 0 1-8 0");
}

</style>
