<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="u6wvk2b2d"/><path class="fkaciwbhb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:folder-search-corner-bulk-sharp" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.fkaciwbhb) {
  d: path("M19.907 21.321a3.83 3.83 0 1 1 1.414-1.414l1.386 1.386a.999.999 0 1 1-1.414 1.414Zm-.614-2.028a1.829 1.829 0 1 0-2.587-2.586a1.829 1.829 0 0 0 2.587 2.586");
}

:global(.u6wvk2b2d) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M3 3h7c.265 0 .52.105.707.293L12.414 5H21a1 1 0 0 1 1 1v5.859a1 1 0 0 1-1.439.899a5.832 5.832 0 0 0-8.396 5.264a5.8 5.8 0 0 0 .256 1.685A1 1 0 0 1 11.465 21H3a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1");
}

</style>
