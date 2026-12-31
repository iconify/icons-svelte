<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="zlwqkrb4e"/><path class="r4qq6ddah"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:man-duocolor-sharp" {...props}></Icon>
<style>
:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.r4qq6ddah) {
  d: path("M8 10h8v5h-2v6h-4v-6H8z");
}

:global(.zlwqkrb4e) {
  stroke-opacity: 0.4;
  d: path("M10 5a2 2 0 1 0 4 0a2 2 0 0 0-4 0");
}

</style>
