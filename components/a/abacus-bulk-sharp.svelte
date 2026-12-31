<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="gc-5skbft"/><path class="ctnb5vfih"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:abacus-bulk-sharp" {...props}></Icon>
<style>
:global(.ctnb5vfih) {
  d: path("M5 3v3h14V3a1 1 0 0 1 2 0v17a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2V3a1 1 0 0 1 2 0m0 11h14V8H5Zm0 2v4h14v-4Z");
}

:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.gc-5skbft) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M9 7v2a1 1 0 0 1-2 0V5a1 1 0 0 1 2 0Zm4 0v2a1 1 0 0 1-2 0V5a1 1 0 0 1 2 0Zm0 8v2a1 1 0 0 1-2 0v-4a1 1 0 0 1 2 0Zm4 0v2a1 1 0 0 1-2 0v-4a1 1 0 0 1 2 0Z");
}

</style>
