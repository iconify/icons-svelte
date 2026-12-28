<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="fppz_k1uw"/><path class="mz1w_bbih"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:dimensions-sharp-duotone" {...props}></Icon>
<style>
:global(.fppz_k1uw) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M9 10C9 9.4477 9.4477 9 10 9L22 9C22.5523 9 23 9.4477 23 10L23 22C23 22.5523 22.5523 23 22 23L10 23C9.4477 23 9 22.5523 9 22Z");
  stroke: none;
}

:global(.gp_8x1bzb) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.mz1w_bbih) {
  d: path("M10 4L22 4M4 10L4 22M1 10L7 10M1 22L7 22M10 1L10 7M22 1L22 7");
}

</style>
