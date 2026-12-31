<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="cpkqufbaa"/><path class="zy1fthb3p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:pencil-off-duotone-sharp" {...props}></Icon>
<style>
:global(.cpkqufbaa) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M12.5 7.5L16 4l4 4l-3.5 3.5Zm1 7L8 20H4v-4l5.5-5.5Z");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.zy1fthb3p) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m4 16l5.5-5.5M13 7l3-3l4 4l-3 3m-3.5 3.5L8 20m0 0H4v-4M2 3l19 19");
}

</style>
