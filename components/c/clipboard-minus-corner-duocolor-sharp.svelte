<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="tk5lf8bih"/><path class="bz3xr0b4v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:clipboard-minus-corner-duocolor-sharp" {...props}></Icon>
<style>
:global(.bz3xr0b4v) {
  d: path("M9 5H5v16h7.355M19 13V5h-4M9 5V3h6v2M9 5v2h6V5");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.tk5lf8bih) {
  stroke-opacity: 0.4;
  d: path("M15 17h6");
}

</style>
