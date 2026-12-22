<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="obsm37bni"/><path class="zy2_3i-_l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:cabin-alt-duocolor-sharp" {...props}></Icon>
<style>
:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.obsm37bni) {
  stroke-opacity: 0.4;
  d: path("M5 11h14m-9 10v-5h4v5");
}

:global(.zy2_3i-_l) {
  d: path("m3 11l9-8l9 8m-2-1.778V21H5V9.222m12-1.778V3");
}

</style>
