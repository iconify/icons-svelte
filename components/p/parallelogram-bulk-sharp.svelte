<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="q3kuelbkn"/><path class="b227960-p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:parallelogram-bulk-sharp" {...props}></Icon>
<style>
:global(.b227960-p) {
  d: path("M21 2a1.002 1.002 0 0 1 .976 1.217l-4 18A1 1 0 0 1 17 22H3a1.002 1.002 0 0 1-.976-1.217l4-18A1 1 0 0 1 7 2ZM7.802 4L4.247 20h11.951l3.555-16Z");
}

:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.q3kuelbkn) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M7 2h14a1.002 1.002 0 0 1 .976 1.217l-4 18A1 1 0 0 1 17 22H3a1.002 1.002 0 0 1-.976-1.217l4-18A1 1 0 0 1 7 2");
}

</style>
