<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zkvpdi-ey"/><path class="q9bu0-bus"/><path class="f6-bx_siw"/><path class="cqw1yd37m"/><path class="hsdocabsb"/><path class="p759u9b6l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:flash-flood-duotone-thin" {...props}></Icon>
<style>
:global(.cqw1yd37m) {
  d: path("M13.5 2 11 4.5h2.5L11 7");
}

:global(.f6-bx_siw) {
  stroke-width: var(--svg-stroke-width--4-5px, 4.5px);
  d: path("m3 18 2.5 -2.5L8 18l2.5 -2.5L13 18l2.5 -2.5L18 18l2.5 -2.5");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.hntgybcog) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

:global(.hsdocabsb) {
  d: path("m3 13 2.5 -2.5L8 13l2.5 -2.5L13 13l2.5 -2.5L18 13l2.5 -2.5");
}

:global(.p759u9b6l) {
  d: path("m3 18 2.5 -2.5L8 18l2.5 -2.5L13 18l2.5 -2.5L18 18l2.5 -2.5");
}

:global(.q9bu0-bus) {
  stroke-width: var(--svg-stroke-width--4-5px, 4.5px);
  d: path("m3 13 2.5 -2.5L8 13l2.5 -2.5L13 13l2.5 -2.5L18 13l2.5 -2.5");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.zkvpdi-ey) {
  stroke-width: var(--svg-stroke-width--4-5px, 4.5px);
  d: path("M13.5 2 11 4.5h2.5L11 7");
  opacity: var(--svg-opacity--0-2, 0.2);
}

</style>
