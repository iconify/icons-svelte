<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="xy-2vsbcg"/><path class="pugb3kvcm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:send-to-back-bulk-sharp" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.pugb3kvcm) {
  d: path("M14 7h2a1 1 0 0 1 1 1v2a1 1 0 0 1-2 0V9h-1a1 1 0 0 1 0-2m-7 9v-2a1 1 0 0 1 2 0v1h1a1 1 0 0 1 0 2H8a1 1 0 0 1-1-1");
}

:global(.xy-2vsbcg) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M10 2a1 1 0 0 1 1 1v7a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V3a1 1 0 0 1 1-1Zm11 11a1 1 0 0 1 1 1v7a1 1 0 0 1-1 1h-7a1 1 0 0 1-1-1v-7a1 1 0 0 1 1-1Z");
}

</style>
