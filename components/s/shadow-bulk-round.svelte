<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="riis51qtn"/><path class="vrq5bccch"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:shadow-bulk-round" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.riis51qtn) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M2 12C2 6.477 6.477 2 12 2s10 4.477 10 10s-4.477 10-10 10S2 17.523 2 12");
}

:global(.vrq5bccch) {
  d: path("M12.01 5a1 1 0 0 1 0 2H12a1 1 0 0 1 0-2ZM18 8a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2Zm1 3a1 1 0 0 1 0 2h-7a1 1 0 0 1 0-2Zm-1 3a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2Zm-5.99 3a1 1 0 0 1 0 2H12a1 1 0 0 1 0-2Z");
}

</style>
