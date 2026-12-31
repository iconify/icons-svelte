<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="unes4ubwz"/><path class="jfbcu2bmf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:table-tennis-bulk-sharp" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.jfbcu2bmf) {
  d: path("M18 4a2 2 0 1 1 3.999-.001A2 2 0 0 1 18 4m-1.293 3.707l-9 9a.999.999 0 1 1-1.414-1.414l9-9a.999.999 0 1 1 1.414 1.414");
}

:global(.unes4ubwz) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M18 4a2 2 0 1 1 3.999-.001A2 2 0 0 1 18 4m-.808 8.777l4.515 4.516a1 1 0 0 1 0 1.414l-3 3a1 1 0 0 1-1.414 0l-4.516-4.515a7.71 7.71 0 1 1 4.415-4.415");
}

</style>
