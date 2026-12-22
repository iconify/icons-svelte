<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="tk5lf8bih"/><path class="cy1pmn5ms"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:chat-minus-corner-duocolor-sharp" {...props}></Icon>
<style>
:global(.cy1pmn5ms) {
  d: path("M11 17H7l-4 4V3h18v10");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.tk5lf8bih) {
  stroke-opacity: 0.4;
  d: path("M15 17h6");
}

</style>
