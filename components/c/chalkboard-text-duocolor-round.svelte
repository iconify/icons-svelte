<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="nb36jyl8e"/><path class="gw8vjbcdn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:chalkboard-text-duocolor-round" {...props}></Icon>
<style>
:global(.gw8vjbcdn) {
  d: path("M10 17H7a4 4 0 0 1-4-4V7a4 4 0 0 1 4-4h10a4 4 0 0 1 4 4v3M7 8h7m-7 4h3");
}

:global(.nb36jyl8e) {
  stroke-opacity: 0.4;
  d: path("m14 19l5-5l2 2l-5 5Z");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
