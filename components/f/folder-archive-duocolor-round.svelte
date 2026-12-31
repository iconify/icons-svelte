<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="b-m5r4x0e"/><path class="aph6habii"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:folder-archive-duocolor-round" {...props}></Icon>
<style>
:global(.aph6habii) {
  d: path("M3 20V6a2 2 0 0 1 2-2h5l2 2h5a4 4 0 0 1 4 4v6a4 4 0 0 1-4 4h-4");
}

:global(.b-m5r4x0e) {
  stroke-opacity: 0.4;
  d: path("M6 7h.01M8 9h.01M6 11h.01M8 15a2 2 0 0 1 2 2v2a1 1 0 0 1-1 1H7a1 1 0 0 1-1-1v-2a2 2 0 0 1 2-2");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
