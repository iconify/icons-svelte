<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wgbyv9z-j"/><path class="m-cxx244e"/><path class="nro21obgm"/><path class="iem1pyb4w"/><path class="v_33wotju"/><path class="me6k632rv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:wind-chill-duotone-thin" {...props}></Icon>
<style>
:global(.hntgybcog) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

:global(.iem1pyb4w) {
  d: path("M16 2v8m-4 0 8 -8");
}

:global(.m-cxx244e) {
  stroke-width: var(--svg-stroke-width--4-5px, 4.5px);
  d: path("M3 14h12a3 3 0 1 1 -3 3");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.me6k632rv) {
  d: path("M4 20h10");
}

:global(.nro21obgm) {
  stroke-width: var(--svg-stroke-width--4-5px, 4.5px);
  d: path("M4 20h10");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.v_33wotju) {
  d: path("M3 14h12a3 3 0 1 1 -3 3");
}

:global(.wgbyv9z-j) {
  stroke-width: var(--svg-stroke-width--4-5px, 4.5px);
  d: path("M16 2v8m-4 0 8 -8");
  opacity: var(--svg-opacity--0-2, 0.2);
}

</style>
