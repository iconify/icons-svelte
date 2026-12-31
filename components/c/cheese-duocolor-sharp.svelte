<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="qsrmafban"/><path class="x4p8ewb-p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:cheese-duocolor-sharp" {...props}></Icon>
<style>
:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.qsrmafban) {
  stroke-opacity: 0.4;
  d: path("M12 10c0 5.33 5 5.33 5 0");
}

:global(.x4p8ewb-p) {
  d: path("m3 10l12-6a6 6 0 0 1 6 6v10h-9a3 3 0 0 0-6 0H3zm0 0h18");
}

</style>
