<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s0phu2bbs"><path class="i_533lmja"/><path class="vlhjfdbfm"/><path class="fxqoxykvf"/><path class="p_eq4505b"/><path class="tp3wfdbxm"/><path class="tkt8arb6a"/><path class="gscwveb_j"/><path class="oqfv9rb9x"/><path class="asewlgb2k"/><path class="mtc590bck"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:hallway-duotone-bold" {...props}></Icon>
<style>
:global(.asewlgb2k) {
  d: path("M6 14a1 1 0 1 0 2 0 1 1 0 1 0 -2 0");
}

:global(.fxqoxykvf) {
  stroke-width: var(--svg-stroke-width--5-5px, 5.5px);
  d: path("M4 21V6h5v15");
  opacity: var(--svg-opacity--0-2, 0.2);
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

:global(.mtc590bck) {
  d: path("M16 14a1 1 0 1 0 2 0 1 1 0 1 0 -2 0");
}

:global(.oqfv9rb9x) {
  d: path("M2 21h20");
}

:global(.p_eq4505b) {
  stroke-width: var(--svg-stroke-width--5-5px, 5.5px);
  d: path("M15 21V6h5v15");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.s0phu2bbs) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2-5px, 2.5px);
}

:global(.tkt8arb6a) {
  d: path("M4 21V6h5v15");
}

:global(.tp3wfdbxm) {
  stroke-width: var(--svg-stroke-width--5-5px, 5.5px);
  d: path("M2 21h20");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.vlhjfdbfm) {
  fill: currentColor;
  d: path("M16 14a1 1 0 1 0 2 0 1 1 0 1 0 -2 0");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

</style>
