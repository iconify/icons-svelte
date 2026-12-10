<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="tkt8arb6a"/><path class="gscwveb_j"/><path class="oqfv9rb9x"/><path class="asewlgb2k"/><path class="mtc590bck"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:hallway-outline-thin" {...props}></Icon>
<style>
:global(.asewlgb2k) {
  d: path("M6 14a1 1 0 1 0 2 0 1 1 0 1 0 -2 0");
}

:global(.gscwveb_j) {
  d: path("M15 21V6h5v15");
}

:global(.hntgybcog) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

:global(.mtc590bck) {
  d: path("M16 14a1 1 0 1 0 2 0 1 1 0 1 0 -2 0");
}

:global(.oqfv9rb9x) {
  d: path("M2 21h20");
}

:global(.tkt8arb6a) {
  d: path("M4 21V6h5v15");
}

</style>
