<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="qbkukry9m"/><path class="dkcu1pbmi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:pants-duocolor-sharp" {...props}></Icon>
<style>
:global(.dkcu1pbmi) {
  d: path("m18 7l2 14h-6l-2-9l-2 9H4L6 7");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.qbkukry9m) {
  stroke-opacity: 0.4;
  d: path("M6 7V3h12v4M6 7h12");
}

</style>
