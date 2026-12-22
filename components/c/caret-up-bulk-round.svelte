<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="cl8p0bcag"/><path class="nvkcaib3q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:caret-up-bulk-round" {...props}></Icon>
<style>
:global(.cl8p0bcag) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M15 15H9a1.416 1.416 0 0 1-1-2.414L10.586 10a2 2 0 0 1 2.828 0L16 12.586A1.416 1.416 0 0 1 15 15");
}

:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.nvkcaib3q) {
  d: path("M9 15a1.416 1.416 0 0 1-1-2.414L10.586 10a2 2 0 0 1 2.828 0L16 12.586A1.416 1.416 0 0 1 15 15Zm4.586-2L12 11.414L10.414 13Z");
}

</style>
