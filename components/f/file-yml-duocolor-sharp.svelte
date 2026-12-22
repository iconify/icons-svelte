<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="u7c1do4-u"/><path class="fmdfjbcbb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:file-yml-duocolor-sharp" {...props}></Icon>
<style>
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

:global(.u7c1do4-u) {
  stroke-opacity: 0.4;
  d: path("m3 15l2 3l2-3m-2 3v3m5 0v-6l2 3l2-3v6m3-6v6h4");
}

</style>
