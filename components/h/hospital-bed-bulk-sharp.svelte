<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="jz3kybb_h"/><path class="xq9v7k9ir"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:hospital-bed-bulk-sharp" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.jz3kybb_h) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M2 11a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1v7a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1Z");
}

:global(.xq9v7k9ir) {
  d: path("M15 3v1h1a1 1 0 0 1 0 2h-1v1a1 1 0 0 1-2 0V6h-1a1 1 0 0 1 0-2h1V3a1 1 0 0 1 2 0M4 7v3h17a1 1 0 0 1 1 1v10a1 1 0 0 1-2 0v-9H8v6a1 1 0 0 1-2 0v-6H4v9a1 1 0 0 1-2 0V7a1 1 0 0 1 2 0");
}

</style>
