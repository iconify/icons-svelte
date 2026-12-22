<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="unczjzl8x"/><path class="w9l2i4-vg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:trees-duocolor-sharp" {...props}></Icon>
<style>
:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.unczjzl8x) {
  stroke-opacity: 0.4;
  d: path("m14 6l2-3l5 7h-3l3 7h-4m0 0v4");
}

:global(.w9l2i4-vg) {
  d: path("m8 5l4 6h-2l3 6H3l3-6H4zm0 12v4");
}

</style>
