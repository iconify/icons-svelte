<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="lykxhubny"/><path class="eiyer-cgq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:panorama-sharp" {...props}></Icon>
<style>
:global(.eiyer-cgq) {
  fill: currentColor;
  d: path("M9 10C9 10.8284 8.3284 11.5 7.5 11.5C6.6716 11.5 6 10.8284 6 10C6 9.1716 6.6716 8.5 7.5 8.5C8.3284 8.5 9 9.1716 9 10Z");
  stroke: none;
}

:global(.gp_8x1bzb) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.lykxhubny) {
  d: path("M2 4C9 6.486 15 6.486 22 4L22 20C15 17.514 9 17.514 2 20ZM8.0041 18.446L14.5 11.7L22 17");
}

</style>
