<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="td_zdjspi"/><path class="nqgpzcc1x"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:bring-to-front-duocolor-sharp" {...props}></Icon>
<style>
:global(.nqgpzcc1x) {
  d: path("M10 4V3H3v7h1m16 4h1v7h-7v-1");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.td_zdjspi) {
  stroke-opacity: 0.4;
  d: path("M8 8h8v8H8Z");
}

</style>
