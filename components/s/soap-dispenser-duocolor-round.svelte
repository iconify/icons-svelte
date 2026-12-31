<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="tbbad3b2i"/><path class="iabg70p4v"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:soap-dispenser-duocolor-round" {...props}></Icon>
<style>
:global(.iabg70p4v) {
  d: path("M7 12a3 3 0 0 1 3-3h4a3 3 0 0 1 3 3v6a3 3 0 0 1-3 3h-4a3 3 0 0 1-3-3Zm3-3V8a1 1 0 0 1 1-1h2a1 1 0 0 1 1 1v1");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.tbbad3b2i) {
  stroke-opacity: 0.4;
  d: path("M12 7V3M9 3h4a2 2 0 0 1 2 2");
}

</style>
