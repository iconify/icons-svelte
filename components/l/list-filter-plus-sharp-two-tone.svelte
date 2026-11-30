<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="gfwg36z_l"/><path class="nc4_jrwqn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:list-filter-plus-sharp-two-tone" {...props}></Icon>
<style>
:global(.gfwg36z_l) {
  stroke-opacity: 0.4;
  d: path("M1 7L15 7");
}

:global(.gp_8x1bzb) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.nc4_jrwqn) {
  d: path("M5 13L19 13M9 19L15 19M20 4L20 10M17 7L23 7");
}

</style>
