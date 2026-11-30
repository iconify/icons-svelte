<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="a40_eqb9a"/><path class="pasgmvbqd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:square-diff-sharp" {...props}></Icon>
<style>
:global(.a40_eqb9a) {
  d: path("M3 3L21 3L21 21L3 21Z");
}

:global(.gp_8x1bzb) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.pasgmvbqd) {
  d: path("M12 6L12 14M8 10L16 10M8 17L16 17");
}

</style>
