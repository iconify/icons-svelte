<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s0phu2bbs"><path class="nzpsuduik"/><path class="i-oorkbhz"/><path class="k6b5p7x3j"/><path class="z77cz-bdw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:oven-outline-bold" {...props}></Icon>
<style>
:global(.i-oorkbhz) {
  d: path("M3 8.5h18");
}

:global(.k6b5p7x3j) {
  d: path("M16 5.5a1 1 0 1 0 2 0 1 1 0 1 0 -2 0");
}

:global(.nzpsuduik) {
  d: path("M3 5a2 2 0 0 1 2 -2h14a2 2 0 0 1 2 2v14a2 2 0 0 1 -2 2H5a2 2 0 0 1 -2 -2Z");
}

:global(.s0phu2bbs) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2-5px, 2.5px);
}

:global(.z77cz-bdw) {
  d: path("M8 12.5h8V17H8Z");
}

</style>
