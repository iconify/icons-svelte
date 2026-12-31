<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="v9mv5ibup"/><path class="aj-03obmc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:elevator-duocolor-sharp" {...props}></Icon>
<style>
:global(.aj-03obmc) {
  d: path("M3 3h10v18H3Zm5 0v18");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.v9mv5ibup) {
  stroke-opacity: 0.4;
  d: path("m17 10l2-2l2 2m-4 4l2 2l2-2");
}

</style>
