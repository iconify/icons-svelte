<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="j72_clbop"/><path class="fmdfjbcbb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:file-env-duocolor-sharp" {...props}></Icon>
<style>
:global(.fmdfjbcbb) {
  d: path("M5 11V3h8m6 6v2m-6-8l6 6m-6-6v6h6");
}

:global(.j72_clbop) {
  stroke-opacity: 0.4;
  d: path("M7 15H3v6h4m-4-3h3m4 3v-6l4 6v-6m3 0l2 6l2-6");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
