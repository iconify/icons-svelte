<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="i5ccmkvbb"/><path class="ahhqo1b4s"/><path class="xco-bxbdz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:signal-off-sharp-two-tone" {...props}></Icon>
<style>
:global(.ahhqo1b4s) {
  d: path("M1.7071 1.7071L22.2929 22.2929");
}

:global(.gp_8x1bzb) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.i5ccmkvbb) {
  stroke-opacity: 0.4;
  d: path("M7 21L7 15M12 21L12 12M17 21L17 17M17 12.3431L17 7M22 17.3431L22 3");
}

:global(.xco-bxbdz) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M1 19L3 19L3 21L1 21Z");
  stroke: none;
}

</style>
