<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="vrgt71nez"/><path class="sdhv85b5f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:ruler-measure-bulk-sharp" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.sdhv85b5f) {
  d: path("M4 8a1 1 0 0 1-2 0V4a1 1 0 0 1 2 0v1h16V4a1 1 0 0 1 2 0v4a1 1 0 0 1-2 0V7H4Zm3 7a1 1 0 0 1-2 0v-3a1 1 0 0 1 2 0Zm4-1a1 1 0 0 1-2 0v-2a1 1 0 0 1 2 0Zm4 0a1 1 0 0 1-2 0v-2a1 1 0 0 1 2 0Zm4 1a1 1 0 0 1-2 0v-3a1 1 0 0 1 2 0Z");
}

:global(.vrgt71nez) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M3 11h18a1 1 0 0 1 1 1v8a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1v-8a1 1 0 0 1 1-1");
}

</style>
