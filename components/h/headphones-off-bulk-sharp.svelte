<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="lbl_kt03d"/><path class="ifesw-bzf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:headphones-off-bulk-sharp" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.ifesw-bzf) {
  d: path("M2.293 21.293L16.032 7.554A6 6 0 0 0 6 12a1 1 0 0 1-2 0a8.003 8.003 0 0 1 13.447-5.862l3.846-3.845a.999.999 0 1 1 1.414 1.414l-19 19a.999.999 0 1 1-1.414-1.414");
}

:global(.lbl_kt03d) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m9 16l-4 4H3a1 1 0 0 1-1-1v-7a1 1 0 0 1 1-1h5a1 1 0 0 1 1 1Zm6-1.757L18.243 11H21a1 1 0 0 1 1 1v7a1 1 0 0 1-1 1h-5a1 1 0 0 1-1-1Z");
}

</style>
