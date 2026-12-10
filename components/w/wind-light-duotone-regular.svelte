<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="ua_7zmbqg"/><path class="gkr5zv4ji"/><path class="sa97qab2r"/><path class="ioxm8ocul"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:wind-light-duotone-regular" {...props}></Icon>
<style>
:global(.gkr5zv4ji) {
  stroke-width: var(--svg-stroke-width--5px, 5px);
  d: path("M7 19h14");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.ioxm8ocul) {
  d: path("M7 19h14");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.sa97qab2r) {
  d: path("M3 9h11a3 3 0 1 0 -3 -3");
}

:global(.ua_7zmbqg) {
  stroke-width: var(--svg-stroke-width--5px, 5px);
  d: path("M3 9h11a3 3 0 1 0 -3 -3");
  opacity: var(--svg-opacity--0-2, 0.2);
}

</style>
