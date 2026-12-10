<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="pw_2w7sdv"/><path class="fx63l30wc"/><path class="os8ad0bkg"/><path class="dm30ufqbv"/><path class="qk25k6boh"/><path class="j0h368bpl"/><path class="ae-e09b3w"/><path class="gpxnhxg6y"/><path class="l_agrx4vc"/><path class="giq5qlbej"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:bookshelf-duotone-thin" {...props}></Icon>
<style>
:global(.ae-e09b3w) {
  d: path("M3 12h18");
}

:global(.dm30ufqbv) {
  stroke-width: var(--svg-stroke-width--4-5px, 4.5px);
  d: path("M10 5v7");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.fx63l30wc) {
  stroke-width: var(--svg-stroke-width--4-5px, 4.5px);
  d: path("M3 12h18");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.giq5qlbej) {
  d: path("M15 14v7");
}

:global(.gpxnhxg6y) {
  d: path("M7 5v7");
}

:global(.hntgybcog) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

:global(.j0h368bpl) {
  d: path("M3 3v18h18V3");
}

:global(.l_agrx4vc) {
  d: path("M10 5v7");
}

:global(.os8ad0bkg) {
  stroke-width: var(--svg-stroke-width--4-5px, 4.5px);
  d: path("M7 5v7");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.pw_2w7sdv) {
  stroke-width: var(--svg-stroke-width--4-5px, 4.5px);
  d: path("M3 3v18h18V3");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.qk25k6boh) {
  stroke-width: var(--svg-stroke-width--4-5px, 4.5px);
  d: path("M15 14v7");
  opacity: var(--svg-opacity--0-2, 0.2);
}

</style>
