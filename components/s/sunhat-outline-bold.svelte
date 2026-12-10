<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s0phu2bbs"><path class="g597t8mkr"/><path class="h_z6hlt9w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:sunhat-outline-bold" {...props}></Icon>
<style>
:global(.g597t8mkr) {
  d: path("M7 16v-5a5 5 0 0 1 10 0v5");
}

:global(.h_z6hlt9w) {
  d: path("M2 15c3 3 17 3 20 0");
}

:global(.s0phu2bbs) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2-5px, 2.5px);
}

</style>
