<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="avsdgfbib"/><path class="cu0a30bpg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:man-bulk-sharp" {...props}></Icon>
<style>
:global(.avsdgfbib) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M9 5a3 3 0 1 1 6 0a3 3 0 0 1-6 0m7 4a1 1 0 0 1 1 1v5a1 1 0 0 1-1 1h-1v5a1 1 0 0 1-1 1h-4a1 1 0 0 1-1-1v-5H8a1 1 0 0 1-1-1v-5a1 1 0 0 1 1-1Z");
}

:global(.cu0a30bpg) {
  d: path("M9 5a3 3 0 1 1 6 0a3 3 0 0 1-6 0");
}

:global(.cuyn6tgcc) {
  fill: currentColor;
}

</style>
