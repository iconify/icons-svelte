<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="pedfumbts"/><path class="fi2r0pf6n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:chart-combo-duocolor-round" {...props}></Icon>
<style>
:global(.fi2r0pf6n) {
  d: path("M7 16v4m6-6v6m6-8v8M3 4v12a4 4 0 0 0 4 4h14");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.pedfumbts) {
  stroke-opacity: 0.4;
  d: path("m3 11l3.681-3.681a4 4 0 0 1 5.047-.5l.544.362a4 4 0 0 0 5.047-.5L21 3");
}

</style>
