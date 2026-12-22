<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="i02ffritz"/><path class="cghntbclb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:squares-plus-duocolor-sharp" {...props}></Icon>
<style>
:global(.cghntbclb) {
  d: path("M3 3h7v7H3Zm0 11h7v7H3Zm11 0h7v7h-7Z");
}

:global(.i02ffritz) {
  stroke-opacity: 0.4;
  d: path("M14 7h6m-3-3v6");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
