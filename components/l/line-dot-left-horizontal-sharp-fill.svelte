<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="tng8_g20m"/><path class="zn81rbcyr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:line-dot-left-horizontal-sharp-fill" {...props}></Icon>
<style>
:global(.gp_8x1bzb) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.tng8_g20m) {
  fill: currentColor;
  d: path("M13 12C13 15.3137 10.3137 18 7 18C3.6863 18 1 15.3137 1 12C1 8.6863 3.6863 6 7 6C10.3137 6 13 8.6863 13 12Z");
  stroke: none;
}

:global(.zn81rbcyr) {
  d: path("M12 12L23 12");
}

</style>
