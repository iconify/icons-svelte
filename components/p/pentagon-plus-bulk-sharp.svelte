<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="tl-m3ln6q"/><path class="kh54macza"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:pentagon-plus-bulk-sharp" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.kh54macza) {
  d: path("M13 10v2h2a1 1 0 0 1 0 2h-2v2a1 1 0 0 1-2 0v-2H9a1 1 0 0 1 0-2h2v-2a1 1 0 0 1 2 0");
}

:global(.tl-m3ln6q) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m12.614 2.211l9 7a1 1 0 0 1 .351 1.052l-3 11A1 1 0 0 1 18 22H6a1 1 0 0 1-.965-.737l-3-11a1 1 0 0 1 .351-1.052l9-7a1 1 0 0 1 1.228 0");
}

</style>
