<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="lynoxt59e"/><path class="uviio9bsr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:folder-upload-corner-duotone" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.lynoxt59e) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M19 6a2 2 0 0 1 2 2v3.535h-.987A4 4 0 0 0 18.018 11h-.03c-1.058 0-2.072.42-2.82 1.168l-3 3a4 4 0 0 0-1.041 3.857V20H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h5l2 2Z");
}

:global(.uviio9bsr) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.127 20H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h5l2 2h7a2 2 0 0 1 2 2v3.535M21 18l-3-3l-3 3m3-3v6");
}

</style>
