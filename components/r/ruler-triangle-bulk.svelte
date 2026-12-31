<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="dh22tqbvr"/><path class="gc5sgemzv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:ruler-triangle-bulk" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.dh22tqbvr) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M12.707 10.293L22 19.586A1.416 1.416 0 0 1 21 22H5a3 3 0 0 1-3-3V3a1.416 1.416 0 0 1 2.414-1Z");
}

:global(.gc5sgemzv) {
  d: path("M5 8a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Zm2 6H3a1 1 0 0 1 0-2h4a1 1 0 0 1 0 2m-2 2a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Z");
}

</style>
