<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="uobmn7udv"/><path class="lrdyfab4u"/><path class="mezup7btv"/><path class="jqp4d5bbv"/><path class="o43ikbc_w"/><path class="ae-e09b3w"/><path class="s9426ibpt"/><path class="g7c6_g9qq"/><path class="h1h08f6go"/><path class="zb-4rhbsf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:map-scale-duotone-regular" {...props}></Icon>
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

:global(.jqp4d5bbv) {
  stroke-width: var(--svg-stroke-width--5px, 5px);
  d: path("M15 12v3");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.lrdyfab4u) {
  stroke-width: var(--svg-stroke-width--5px, 5px);
  d: path("M3 7v10");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.mezup7btv) {
  stroke-width: var(--svg-stroke-width--5px, 5px);
  d: path("M9 12v3");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.o43ikbc_w) {
  stroke-width: var(--svg-stroke-width--5px, 5px);
  d: path("M21 7v10");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.s9426ibpt) {
  d: path("M3 7v10");
}

:global(.uobmn7udv) {
  stroke-width: var(--svg-stroke-width--5px, 5px);
  d: path("M3 12h18");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.zb-4rhbsf) {
  d: path("M21 7v10");
}

</style>
