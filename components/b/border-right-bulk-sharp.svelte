<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="a-62-0yts"/><path class="fwkmwd-zj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:border-right-bulk-sharp" {...props}></Icon>
<style>
:global(.a-62-0yts) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M22 3v18a1 1 0 0 1-2 0V3a1 1 0 0 1 2 0");
}

:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.fwkmwd-zj) {
  d: path("M3.01 2a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Zm4 0a1 1 0 0 1 0 2H7a1 1 0 0 1 0-2Zm5 0a1 1 0 0 1 0 2H12a1 1 0 0 1 0-2Zm5 0a1 1 0 0 1 0 2H17a1 1 0 0 1 0-2Zm-14 4a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Zm9 0a1 1 0 0 1 0 2H12a1 1 0 0 1 0-2Zm-9 5a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Zm4 0a1 1 0 0 1 0 2H7a1 1 0 0 1 0-2Zm5 0a1 1 0 0 1 0 2H12a1 1 0 0 1 0-2Zm5 0a1 1 0 0 1 0 2H17a1 1 0 0 1 0-2Zm-14 5a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Zm9 0a1 1 0 0 1 0 2H12a1 1 0 0 1 0-2Zm-9 4a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Zm4 0a1 1 0 0 1 0 2H7a1 1 0 0 1 0-2Zm5 0a1 1 0 0 1 0 2H12a1 1 0 0 1 0-2Zm5 0a1 1 0 0 1 0 2H17a1 1 0 0 1 0-2Z");
}

</style>
