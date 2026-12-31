<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="a9lah4brk"/><path class="h77stqb5o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:floor-lamp-bulk-round" {...props}></Icon>
<style>
:global(.a9lah4brk) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M16 11H8a2.32 2.32 0 0 1-2.131-3.232l1.692-3.95A3 3 0 0 1 10.319 2h3.362c1.2 0 2.285.715 2.758 1.818l1.692 3.95A2.32 2.32 0 0 1 16 11");
}

:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.h77stqb5o) {
  d: path("M8 20h3V10a1 1 0 0 1 2 0v10h3a1 1 0 0 1 0 2H8a1 1 0 0 1 0-2");
}

</style>
