<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="iezi26bvx"/><path class="msoj4rv8n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:gradient-diamond-bulk-sharp" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.iezi26bvx) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M2 21V3a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1v18a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1m10-4l5-5l-5-5l-5 5Z");
}

:global(.msoj4rv8n) {
  d: path("m12.707 6.293l5 5a1 1 0 0 1 0 1.414l-5 5a1 1 0 0 1-1.414 0l-5-5a.997.997 0 0 1 0-1.414l5-5a.997.997 0 0 1 1.414 0M8.414 12L12 15.586L15.586 12L12 8.414Z");
}

</style>
