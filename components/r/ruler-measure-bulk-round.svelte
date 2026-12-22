<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="g1pumq3_g"/><path class="sdhv85b5f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:ruler-measure-bulk-round" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.g1pumq3_g) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M2 15a4 4 0 0 1 4-4h12a4 4 0 0 1 4 4v2a4 4 0 0 1-4 4H6a4 4 0 0 1-4-4Z");
}

:global(.sdhv85b5f) {
  d: path("M4 8a1 1 0 0 1-2 0V4a1 1 0 0 1 2 0v1h16V4a1 1 0 0 1 2 0v4a1 1 0 0 1-2 0V7H4Zm3 7a1 1 0 0 1-2 0v-3a1 1 0 0 1 2 0Zm4-1a1 1 0 0 1-2 0v-2a1 1 0 0 1 2 0Zm4 0a1 1 0 0 1-2 0v-2a1 1 0 0 1 2 0Zm4 1a1 1 0 0 1-2 0v-3a1 1 0 0 1 2 0Z");
}

</style>
