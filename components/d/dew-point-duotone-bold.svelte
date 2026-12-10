<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s0phu2bbs"><path class="vrjznzvwg"/><path class="inwb-c11n"/><path class="ukztoppiz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:dew-point-duotone-bold" {...props}></Icon>
<style>
:global(.inwb-c11n) {
  d: path("m12 3 2.5 2.5a2.5 2.5 0 0 1 -5 0Z");
}

:global(.s0phu2bbs) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2-5px, 2.5px);
}

:global(.ukztoppiz) {
  d: path("M20 11a8 8 0 0 1 -16 0");
}

:global(.vrjznzvwg) {
  fill: currentColor;
  d: path("m12 3 2.5 2.5a2.5 2.5 0 0 1 -5 0Z");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

</style>
