<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="t_x5kggjl"/><path class="xpexv5jqs"/><path class="xo8jxfiny"/><path class="pnx54ub2m"/><path class="uunk74blu"/><path class="ayo73pbzj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="solar:umbrella-off-linear" {...props}></Icon>
<style>
:global(.ayo73pbzj) {
  d: path("M2 2L22 22");
}

:global(.hntgybcog) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

:global(.pnx54ub2m) {
  d: path("M16.9146 12C16.6355 9.2887 15.5545 2 12.0003 2C10.4518 2 9.3728 3.3836 8.625 5.1693");
}

:global(.t_x5kggjl) {
  d: path("M15.4558 12H21.524C21.787 12 22.0002 11.7868 22.0002 11.5238C22.0002 6.264 17.7362 2 12.4764 2H11.524C9.7809 2 8.1471 2.4683 6.7417 3.2859");
}

:global(.uunk74blu) {
  d: path("M7.79054 7.79053C7.39554 9.41873 7.18764 11.0128 7.08594 12");
}

:global(.xo8jxfiny) {
  d: path("M12 12V20C12 21.1046 11.1046 22 10 22C8.8954 22 8 21.1046 8 20V19");
}

:global(.xpexv5jqs) {
  d: path("M4.7895 4.78955C3.066 6.51295 2 8.89395 2 11.5239C2 11.7869 2.2132 12.0001 2.4762 12.0001H12");
}

</style>
