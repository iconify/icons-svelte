<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="riis51qtn"/><path class="nxueqkbnu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:circle-skip-forward-bulk" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.nxueqkbnu) {
  d: path("m10.414 8.586l2 2a2 2 0 0 1 0 2.828l-2 2A2 2 0 0 1 7 14v-4a2 2 0 0 1 3.414-1.414M17 15a1 1 0 0 1-2 0V9a1 1 0 0 1 2 0Zm-8-5v4l2-2Z");
}

:global(.riis51qtn) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M2 12C2 6.477 6.477 2 12 2s10 4.477 10 10s-4.477 10-10 10S2 17.523 2 12");
}

</style>
