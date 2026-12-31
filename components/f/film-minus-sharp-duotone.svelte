<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="rspe_wn1v"/><path class="nwrsf-btn"/><path class="j21bw5e7j"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:film-minus-sharp-duotone" {...props}></Icon>
<style>
:global(.gp_8x1bzb) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.j21bw5e7j) {
  d: path("M15 4L23 4");
}

:global(.nwrsf-btn) {
  fill: currentColor;
  d: path("M8 13L14 13L14 20L8 20ZM3 6.5L6 6.5L6 8.5L3 8.5ZM3 11L6 11L6 13L3 13ZM3 15.5L6 15.5L6 17.5L3 17.5ZM16 15.5L19 15.5L19 17.5L16 17.5Z");
  stroke: none;
}

:global(.rspe_wn1v) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M8 11.0001L20 11C20.5523 11 21 11.4477 21 12L21 21C21 21.5523 20.5523 22 20 22L2 22C1.4477 22 1 21.5523 1 21L1 3C1 2.4477 1.4477 2 2 2L10 2L10 4.0001L8 4.0001Z");
  stroke: none;
}

</style>
