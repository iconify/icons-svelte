<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="c67kssu9g"/><path class="fmdfjbcbb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:file-diff-duocolor-sharp" {...props}></Icon>
<style>
:global(.c67kssu9g) {
  stroke-opacity: 0.4;
  d: path("M4 18h6m-3-3v6m7-3h6");
}

:global(.fmdfjbcbb) {
  d: path("M5 11V3h8m6 6v2m-6-8l6 6m-6-6v6h6");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
