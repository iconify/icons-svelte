<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ic8fm_bex"/><path class="l4zkxobfk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:credit-card-edit-corner-bulk-sharp" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.ic8fm_bex) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M3 4h18a1 1 0 0 1 1 1v4a2 2 0 0 1-2 2h-2a3 3 0 0 0-2.125.875l-4 4A3 3 0 0 0 11 18v1a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V5a1 1 0 0 1 1-1");
}

:global(.l4zkxobfk) {
  d: path("M21 8a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Zm-7.707 9.293l4-4a1 1 0 0 1 1.414 0l3 3a1 1 0 0 1 0 1.414l-4 4A1 1 0 0 1 17 22h-3a1 1 0 0 1-1-1v-3c0-.265.105-.52.293-.707M7 14h4a1 1 0 0 1 0 2H7a1 1 0 0 1 0-2");
}

</style>
