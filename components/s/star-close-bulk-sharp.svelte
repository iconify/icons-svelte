<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="a3d62vbws"/><path class="ut18adyjd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:star-close-bulk-sharp" {...props}></Icon>
<style>
:global(.a3d62vbws) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m12.894 2.553l2.766 5.531l6.481.926a1.001 1.001 0 0 1 .566 1.697l-4.636 4.636l.915 5.493a1 1 0 0 1-.392.968a1 1 0 0 1-1.041.09L12 19.118l-5.553 2.776a1 1 0 0 1-1.041-.09a1 1 0 0 1-.392-.968l.915-5.493l-4.636-4.636a1.001 1.001 0 0 1 .566-1.697l6.481-.926l2.766-5.531a.998.998 0 0 1 1.788 0");
}

:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.ut18adyjd) {
  d: path("M10.957 11.043L12 12.086l1.043-1.043a.999.999 0 1 1 1.414 1.414L13.414 13.5l1.043 1.043a.999.999 0 1 1-1.414 1.414L12 14.914l-1.043 1.043a.999.999 0 1 1-1.414-1.414l1.043-1.043l-1.043-1.043a.999.999 0 1 1 1.414-1.414");
}

</style>
