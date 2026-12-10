<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s0phu2bbs"><path class="xrlw61b6l"/><path class="v79iaqbup"/><path class="rkw5arbmk"/><path class="otdaw7b7h"/><path class="ecphaeb1l"/><path class="j0h368bpl"/><path class="ae-e09b3w"/><path class="gpxnhxg6y"/><path class="l_agrx4vc"/><path class="giq5qlbej"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:bookshelf-duotone-bold" {...props}></Icon>
<style>
:global(.ae-e09b3w) {
  d: path("M3 12h18");
}

:global(.ecphaeb1l) {
  stroke-width: var(--svg-stroke-width--5-5px, 5.5px);
  d: path("M15 14v7");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.giq5qlbej) {
  d: path("M15 14v7");
}

:global(.gpxnhxg6y) {
  d: path("M7 5v7");
}

:global(.j0h368bpl) {
  d: path("M3 3v18h18V3");
}

:global(.l_agrx4vc) {
  d: path("M10 5v7");
}

:global(.otdaw7b7h) {
  stroke-width: var(--svg-stroke-width--5-5px, 5.5px);
  d: path("M10 5v7");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.rkw5arbmk) {
  stroke-width: var(--svg-stroke-width--5-5px, 5.5px);
  d: path("M7 5v7");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.s0phu2bbs) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2-5px, 2.5px);
}

:global(.v79iaqbup) {
  stroke-width: var(--svg-stroke-width--5-5px, 5.5px);
  d: path("M3 12h18");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.xrlw61b6l) {
  stroke-width: var(--svg-stroke-width--5-5px, 5.5px);
  d: path("M3 3v18h18V3");
  opacity: var(--svg-opacity--0-2, 0.2);
}

</style>
