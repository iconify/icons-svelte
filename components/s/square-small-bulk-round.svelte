<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="nyw1dcbjd"/><path class="dqfechk2c"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:square-small-bulk-round" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.dqfechk2c) {
  d: path("M10 7h4a3 3 0 0 1 3 3v4a3 3 0 0 1-3 3h-4a3 3 0 0 1-3-3v-4a3 3 0 0 1 3-3m-1 7a.997.997 0 0 0 1 1h4a.997.997 0 0 0 1-1v-4a.997.997 0 0 0-1-1h-4a.997.997 0 0 0-1 1Z");
}

:global(.nyw1dcbjd) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M10 7h4a3 3 0 0 1 3 3v4a3 3 0 0 1-3 3h-4a3 3 0 0 1-3-3v-4a3 3 0 0 1 3-3");
}

</style>
