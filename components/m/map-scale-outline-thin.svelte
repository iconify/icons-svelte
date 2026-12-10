<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ae-e09b3w"/><path class="s9426ibpt"/><path class="g7c6_g9qq"/><path class="h1h08f6go"/><path class="zb-4rhbsf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:map-scale-outline-thin" {...props}></Icon>
<style>
:global(.ae-e09b3w) {
  d: path("M3 12h18");
}

:global(.g7c6_g9qq) {
  d: path("M9 12v3");
}

:global(.h1h08f6go) {
  d: path("M15 12v3");
}

:global(.hntgybcog) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

:global(.s9426ibpt) {
  d: path("M3 7v10");
}

:global(.zb-4rhbsf) {
  d: path("M21 7v10");
}

</style>
