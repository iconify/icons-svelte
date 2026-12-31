<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ote_pgkfx"/><path class="h-x0ow4_p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:tie-bulk" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.h-x0ow4_p) {
  d: path("M10 6h4a1 1 0 0 1 0 2h-4a1 1 0 0 1 0-2");
}

:global(.ote_pgkfx) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M7.553 4.342A1.618 1.618 0 0 1 9 2h6a1.616 1.616 0 0 1 1.447 2.342L15.08 7.077l2.673 8.02c.24.719.053 1.511-.483 2.047L13.414 21a2 2 0 0 1-2.828 0L6.73 17.144a2 2 0 0 1-.483-2.047l2.673-8.02Z");
}

</style>
