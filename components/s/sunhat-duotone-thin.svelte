<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="idonjfkkc"/><path class="r9zg323tb"/><path class="g597t8mkr"/><path class="h_z6hlt9w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:sunhat-duotone-thin" {...props}></Icon>
<style>
:global(.g597t8mkr) {
  d: path("M7 16v-5a5 5 0 0 1 10 0v5");
}

:global(.h_z6hlt9w) {
  d: path("M2 15c3 3 17 3 20 0");
}

:global(.hntgybcog) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

:global(.idonjfkkc) {
  stroke-width: var(--svg-stroke-width--4-5px, 4.5px);
  d: path("M7 16v-5a5 5 0 0 1 10 0v5");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.r9zg323tb) {
  stroke-width: var(--svg-stroke-width--4-5px, 4.5px);
  d: path("M2 15c3 3 17 3 20 0");
  opacity: var(--svg-opacity--0-2, 0.2);
}

</style>
