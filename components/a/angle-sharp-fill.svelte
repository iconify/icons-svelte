<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="v24r8-c_c"/><path class="ehie_xb1d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:angle-sharp-fill" {...props}></Icon>
<style>
:global(.ehie_xb1d) {
  d: path("M22 21L3 21L11.6523 2.4222");
}

:global(.gp_8x1bzb) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.v24r8-c_c) {
  fill: currentColor;
  d: path("M3 21L7.1053 12.1852C10.3544 13.9258 12.3832 17.314 12.3832 21Z");
  stroke: none;
}

</style>
