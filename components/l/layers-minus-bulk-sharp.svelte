<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ba9qrbb8a"/><path class="vv0dhxbvc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:layers-minus-bulk-sharp" {...props}></Icon>
<style>
:global(.ba9qrbb8a) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m7.553 5.106l4-2a1 1 0 0 1 .894 0l8 4a.998.998 0 0 1 0 1.788l-8 4a1 1 0 0 1-.894 0l-8-4a.998.998 0 0 1 0-1.788Z");
}

:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.vv0dhxbvc) {
  d: path("m4.447 11.106l8 4a1 1 0 1 1-.894 1.788l-8-4a1 1 0 1 1 .894-1.788m0 4l8 4a1 1 0 1 1-.894 1.788l-8-4a1 1 0 1 1 .894-1.788M15 17h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
