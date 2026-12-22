<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="hu_l8jwwv"/><path class="b8z5hk0cz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:folder-clock-corner-duotone" {...props}></Icon>
<style>
:global(.b8z5hk0cz) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10.063 20H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h5l2 2h7a2 2 0 0 1 2 2v2.253M14 18a4 4 0 1 0 8 0a4 4 0 0 0-8 0m4-1v1h1");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.hu_l8jwwv) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M19 6a2 2 0 0 1 2 2v2.253h-.975A8.01 8.01 0 0 0 10.247 20H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h5l2 2Z");
}

</style>
