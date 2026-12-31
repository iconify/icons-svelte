<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="a745wvbom"/><path class="jac-jbb-m"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:pencil-off-duocolor" {...props}></Icon>
<style>
:global(.a745wvbom) {
  stroke-opacity: 0.4;
  d: path("M8 20H4v-4M2 3l19 19");
}

:global(.jac-jbb-m) {
  d: path("m4 16l5.5-5.5M13 7l2-2a1.414 1.414 0 0 1 2 0l2 2a1.414 1.414 0 0 1 0 2l-2 2m-3.5 3.5L8 20");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
