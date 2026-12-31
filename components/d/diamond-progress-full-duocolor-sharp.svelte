<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="w2kmlhxgv"/><path class="fs89iqu4z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:diamond-progress-full-duocolor-sharp" {...props}></Icon>
<style>
:global(.fs89iqu4z) {
  d: path("m17 17l-5 5L2 12L12 2l10 10z");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.w2kmlhxgv) {
  stroke-opacity: 0.4;
  d: path("m12 7l5 5l-5 5l-5-5Z");
}

</style>
