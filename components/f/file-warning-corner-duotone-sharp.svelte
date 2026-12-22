<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="nkqt3u6na"/><path class="bo19jbcjd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:file-warning-corner-duotone-sharp" {...props}></Icon>
<style>
:global(.bo19jbcjd) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13 3H5v18h9M13 3l6 6m-6-6v6h6m-1 6v3m0 3h.01");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.nkqt3u6na) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m13 3l6 6h-1.201l-.088.307l-.19.654a1.4 1.4 0 0 1-.435.675l-.867.74c-.123.104-.267.178-.401.265A4 4 0 0 0 14 15v6H5V3Zm0 5h4l-4-4Z");
}

</style>
