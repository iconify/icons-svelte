<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="juylqzbko"/><path class="ris1n3wxe"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:credit-card-return-corner-duocolor-sharp" {...props}></Icon>
<style>
:global(.juylqzbko) {
  stroke-opacity: 0.4;
  d: path("M21 15v3h-7m3-3l-3 3l3 3");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.ris1n3wxe) {
  d: path("M10 19H3V5h18v6M3 9h18M7 15h4");
}

</style>
