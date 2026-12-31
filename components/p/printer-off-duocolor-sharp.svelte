<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="lx_rxmrua"/><path class="aoz-icbnk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:printer-off-duocolor-sharp" {...props}></Icon>
<style>
:global(.aoz-icbnk) {
  d: path("M6 17H3V7h4m6 0h8v8M9 3h9v4");
}

:global(.lx_rxmrua) {
  stroke-opacity: 0.4;
  d: path("M18 18v3H6v-6h9M2 2l20 20");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
