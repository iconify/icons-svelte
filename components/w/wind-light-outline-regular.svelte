<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="sa97qab2r"/><path class="ioxm8ocul"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:wind-light-outline-regular" {...props}></Icon>
<style>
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

</style>
