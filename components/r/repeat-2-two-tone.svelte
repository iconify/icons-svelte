<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="o59dwbc0w"/><path class="hf5kbdbpu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:repeat-2-two-tone" {...props}></Icon>
<style>
:global(.hf5kbdbpu) {
  d: path("M21 18L18 21L15 18M18 21L18 9C18 7.3431 16.6569 6 15 6L13 6");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.o59dwbc0w) {
  stroke-opacity: 0.4;
  d: path("M3 6L6 3L9 6M6 3L6 15C6 16.6569 7.3431 18 9 18L11 18");
}

</style>
