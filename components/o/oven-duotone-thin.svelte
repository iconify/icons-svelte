<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="mzsthfbrb"/><path class="g6gzwmwby"/><path class="c2eb0u2bn"/><path class="nzpsuduik"/><path class="i-oorkbhz"/><path class="k6b5p7x3j"/><path class="z77cz-bdw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:oven-duotone-thin" {...props}></Icon>
<style>
:global(.c2eb0u2bn) {
  fill: currentColor;
  d: path("M8 12.5h8V17H8Z");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

:global(.g6gzwmwby) {
  fill: currentColor;
  d: path("M16 5.5a1 1 0 1 0 2 0 1 1 0 1 0 -2 0");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

:global(.hntgybcog) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

:global(.i-oorkbhz) {
  d: path("M3 8.5h18");
}

:global(.k6b5p7x3j) {
  d: path("M16 5.5a1 1 0 1 0 2 0 1 1 0 1 0 -2 0");
}

:global(.mzsthfbrb) {
  fill: currentColor;
  d: path("M3 5a2 2 0 0 1 2 -2h14a2 2 0 0 1 2 2v14a2 2 0 0 1 -2 2H5a2 2 0 0 1 -2 -2Z");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

:global(.nzpsuduik) {
  d: path("M3 5a2 2 0 0 1 2 -2h14a2 2 0 0 1 2 2v14a2 2 0 0 1 -2 2H5a2 2 0 0 1 -2 -2Z");
}

:global(.z77cz-bdw) {
  d: path("M8 12.5h8V17H8Z");
}

</style>
