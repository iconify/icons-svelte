<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="tvkuwwubr"/><path class="maa47xbfa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:border-horizontal-bulk-round" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.maa47xbfa) {
  d: path("M3.01 2a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Zm4 0a1 1 0 0 1 0 2H7a1 1 0 0 1 0-2Zm5 0a1 1 0 0 1 0 2H12a1 1 0 0 1 0-2Zm5 0a1 1 0 0 1 0 2H17a1 1 0 0 1 0-2Zm3.98 2a1 1 0 0 1 0-2H21a1 1 0 0 1 0 2ZM3.01 6a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Zm9 0a1 1 0 0 1 0 2H12a1 1 0 0 1 0-2Zm8.98 2a1 1 0 0 1 0-2H21a1 1 0 0 1 0 2ZM3.01 16a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Zm9 0a1 1 0 0 1 0 2H12a1 1 0 0 1 0-2Zm8.98 2a1 1 0 0 1 0-2H21a1 1 0 0 1 0 2ZM3.01 20a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Zm4 0a1 1 0 0 1 0 2H7a1 1 0 0 1 0-2Zm5 0a1 1 0 0 1 0 2H12a1 1 0 0 1 0-2Zm5 0a1 1 0 0 1 0 2H17a1 1 0 0 1 0-2Zm3.98 2a1 1 0 0 1 0-2H21a1 1 0 0 1 0 2Z");
}

:global(.tvkuwwubr) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M3 11h18a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2");
}

</style>
