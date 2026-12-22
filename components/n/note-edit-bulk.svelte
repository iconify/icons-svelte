<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="i186345jk"/><path class="wr4vhrb1h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:note-edit-bulk" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.i186345jk) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M11 3c.265 0 .52.105.707.293l9 9A1 1 0 0 1 21 13v5a3 3 0 0 1-3 3H6a3 3 0 0 1-3-3V6a3 3 0 0 1 3-3Z");
}

:global(.wr4vhrb1h) {
  d: path("M8 12c0-.265.105-.52.293-.707L16.586 3a2 2 0 0 1 2.828 0L21 4.586a2 2 0 0 1 0 2.828l-2.292 2.293h-.001l-6 6A1 1 0 0 1 12 16H9a1 1 0 0 1-1-1Z");
}

</style>
