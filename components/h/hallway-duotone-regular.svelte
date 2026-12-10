<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="i_533lmja"/><path class="vlhjfdbfm"/><path class="u-o7sm7hr"/><path class="tga7cnz8k"/><path class="lbkuffism"/><path class="tkt8arb6a"/><path class="gscwveb_j"/><path class="oqfv9rb9x"/><path class="asewlgb2k"/><path class="mtc590bck"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:hallway-duotone-regular" {...props}></Icon>
<style>
:global(.asewlgb2k) {
  d: path("M6 14a1 1 0 1 0 2 0 1 1 0 1 0 -2 0");
}

:global(.gscwveb_j) {
  d: path("M15 21V6h5v15");
}

:global(.i_533lmja) {
  fill: currentColor;
  d: path("M6 14a1 1 0 1 0 2 0 1 1 0 1 0 -2 0");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

:global(.lbkuffism) {
  stroke-width: var(--svg-stroke-width--5px, 5px);
  d: path("M2 21h20");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.mtc590bck) {
  d: path("M16 14a1 1 0 1 0 2 0 1 1 0 1 0 -2 0");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.oqfv9rb9x) {
  d: path("M2 21h20");
}

:global(.tga7cnz8k) {
  stroke-width: var(--svg-stroke-width--5px, 5px);
  d: path("M15 21V6h5v15");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.tkt8arb6a) {
  d: path("M4 21V6h5v15");
}

:global(.u-o7sm7hr) {
  stroke-width: var(--svg-stroke-width--5px, 5px);
  d: path("M4 21V6h5v15");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.vlhjfdbfm) {
  fill: currentColor;
  d: path("M16 14a1 1 0 1 0 2 0 1 1 0 1 0 -2 0");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

</style>
