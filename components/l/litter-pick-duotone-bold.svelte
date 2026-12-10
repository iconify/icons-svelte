<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s0phu2bbs"><path class="k9wsozbjv"/><path class="ka-rxzb9o"/><path class="g5jrsybhk"/><path class="mboms7b8z"/><path class="rwivcnwaw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:litter-pick-duotone-bold" {...props}></Icon>
<style>
:global(.g5jrsybhk) {
  d: path("m15 12 -3 3");
}

:global(.k9wsozbjv) {
  fill: currentColor;
  d: path("M10 17.5h6v3h-6Z");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

:global(.ka-rxzb9o) {
  d: path("m6 3 9 9");
}

:global(.mboms7b8z) {
  d: path("m15 12 3 3");
}

:global(.rwivcnwaw) {
  d: path("M10 17.5h6v3h-6Z");
}

:global(.s0phu2bbs) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2-5px, 2.5px);
}

</style>
