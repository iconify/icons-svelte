<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="rjl4mfd8r"/><path class="lb000lblg"/><path class="bt-2ltbvu"/><path class="kjd-m8bgv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:current-location-duotone-regular" {...props}></Icon>
<style>
:global(.bt-2ltbvu) {
  d: path("M5.42 14.11a7 7 0 0 1 13.16 0");
}

:global(.kjd-m8bgv) {
  d: path("M2.6 13.08a10 10 0 0 1 18.8 0");
}

:global(.lb000lblg) {
  d: path("M9 16.5a3 3 0 1 0 6 0 3 3 0 1 0 -6 0");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.rjl4mfd8r) {
  fill: currentColor;
  d: path("M9 16.5a3 3 0 1 0 6 0 3 3 0 1 0 -6 0");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

</style>
