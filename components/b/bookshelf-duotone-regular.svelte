<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="f3cebcb9d"/><path class="uobmn7udv"/><path class="uw6h7m3cq"/><path class="xpwqby-1h"/><path class="i-1606sla"/><path class="j0h368bpl"/><path class="ae-e09b3w"/><path class="gpxnhxg6y"/><path class="l_agrx4vc"/><path class="giq5qlbej"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:bookshelf-duotone-regular" {...props}></Icon>
<style>
:global(.ae-e09b3w) {
  d: path("M3 12h18");
}

:global(.f3cebcb9d) {
  stroke-width: var(--svg-stroke-width--5px, 5px);
  d: path("M3 3v18h18V3");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.giq5qlbej) {
  d: path("M15 14v7");
}

:global(.gpxnhxg6y) {
  d: path("M7 5v7");
}

:global(.i-1606sla) {
  stroke-width: var(--svg-stroke-width--5px, 5px);
  d: path("M15 14v7");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.j0h368bpl) {
  d: path("M3 3v18h18V3");
}

:global(.l_agrx4vc) {
  d: path("M10 5v7");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.uobmn7udv) {
  stroke-width: var(--svg-stroke-width--5px, 5px);
  d: path("M3 12h18");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.uw6h7m3cq) {
  stroke-width: var(--svg-stroke-width--5px, 5px);
  d: path("M7 5v7");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.xpwqby-1h) {
  stroke-width: var(--svg-stroke-width--5px, 5px);
  d: path("M10 5v7");
  opacity: var(--svg-opacity--0-2, 0.2);
}

</style>
