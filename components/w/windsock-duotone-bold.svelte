<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s0phu2bbs"><path class="hko1ug_8l"/><path class="jrmqdhyqk"/><path class="fsymu9q7s"/><path class="gk2sjf0kf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:windsock-duotone-bold" {...props}></Icon>
<style>
:global(.fsymu9q7s) {
  d: path("M8.5 6h6l6 6 -6 6h-6Z");
}

:global(.gk2sjf0kf) {
  d: path("M14.5 6v12");
}

:global(.hko1ug_8l) {
  fill: currentColor;
  d: path("M8.5 6h6l6 6 -6 6h-6Z");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

:global(.jrmqdhyqk) {
  d: path("M5.5 3v18");
}

:global(.s0phu2bbs) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2-5px, 2.5px);
}

</style>
