<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="y2z9g3bsb"/><path class="iz-9jac4h"/><path class="uxyzhxvwz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:doormat-duotone-regular" {...props}></Icon>
<style>
:global(.iz-9jac4h) {
  d: path("M2 18 7 6h10l5 12Z");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.uxyzhxvwz) {
  d: path("M7 12h10");
}

:global(.y2z9g3bsb) {
  fill: currentColor;
  d: path("M2 18 7 6h10l5 12Z");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

</style>
