<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="huehz0upv"/><path class="hh27xrbce"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:list-close-bulk-round" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.hh27xrbce) {
  d: path("M14 5a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Zm-2 5a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Zm-2 5a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2Z");
}

:global(.huehz0upv) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m18 13.586l1.293-1.293a.999.999 0 1 1 1.414 1.414L19.414 15l1.293 1.293a.999.999 0 1 1-1.414 1.414L18 16.414l-1.293 1.293a.999.999 0 1 1-1.414-1.414L16.586 15l-1.293-1.293a.999.999 0 1 1 1.414-1.414Z");
}

</style>
