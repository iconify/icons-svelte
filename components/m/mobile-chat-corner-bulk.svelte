<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="oasdbccfq"/><path class="j8-oeybaz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:mobile-chat-corner-bulk" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.j8-oeybaz) {
  d: path("m17.414 20l-1.707 1.707A1 1 0 0 1 14 21v-5a2 2 0 0 1 2-2h4a2 2 0 0 1 2 2v2a2 2 0 0 1-2 2Z");
}

:global(.oasdbccfq) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M12 16v5a1 1 0 0 1-1 1H5a3 3 0 0 1-3-3V5a3 3 0 0 1 3-3h6a3 3 0 0 1 3 3v7c0 .325-.158.63-.424.817a3.6 3.6 0 0 0-.487.432A4 4 0 0 0 12 16");
}

</style>
