<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="gjj2vbc3q"/><path class="x6o9jfbrs"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:send-to-back-duocolor-sharp" {...props}></Icon>
<style>
:global(.gjj2vbc3q) {
  stroke-opacity: 0.4;
  d: path("M14 8h2v2m-6 6H8v-2");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.x6o9jfbrs) {
  d: path("M3 3h7v7H3Zm11 11h7v7h-7Z");
}

</style>
