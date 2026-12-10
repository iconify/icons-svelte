<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="d1dzqebry"/><path class="o3ru9nfll"/><path class="ou7yjlb1b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:toothbrush-outline-regular" {...props}></Icon>
<style>
:global(.d1dzqebry) {
  d: path("M4 20 15 9");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.o3ru9nfll) {
  d: path("m13 7 4 -4 4 4 -4 4Z");
}

:global(.ou7yjlb1b) {
  d: path("m15 5 4 4");
}

</style>
