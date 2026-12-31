<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="jpsmd0d2g"/><path class="a98zccc8k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:gradient-angular-bulk" {...props}></Icon>
<style>
:global(.a98zccc8k) {
  d: path("M6 12a6 6 0 1 1 12 0a6 6 0 0 1-12 0m5 3.875V12a1 1 0 0 1 2 0v3.875A4.002 4.002 0 0 0 12 8a4 4 0 0 0-1 7.875");
}

:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.jpsmd0d2g) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M5 2h14a3 3 0 0 1 3 3v14a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3V5a3 3 0 0 1 3-3m7 5a5 5 0 1 0 .001 10.001A5 5 0 0 0 12 7");
}

</style>
