<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="vmymmzbcv"/><path class="emyqwebsm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:clouds-duocolor-sharp" {...props}></Icon>
<style>
:global(.emyqwebsm) {
  d: path("M6.111 21a3.111 3.111 0 1 1 0-6.222c1.556-4.667 8.556-3.89 8.556 1.555a2.333 2.333 0 0 1 0 4.667Z");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.vmymmzbcv) {
  stroke-opacity: 0.4;
  d: path("M7.131 8.326a3.11 3.11 0 0 1 2.98-2.215c1.556-4.667 8.556-3.889 8.556 1.556a2.333 2.333 0 0 1 0 4.666");
}

</style>
