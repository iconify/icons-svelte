<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><circle class="nd-3gubon"/><path class="a6jo9qb1m"/><path class="x43s2zn6y"/><path class="pfllnjb4h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="solar:alarm-plus-line-duotone" {...props}></Icon>
<style>
:global(.a6jo9qb1m) {
  d: path("M15 13L12 13M12 13L9 13M12 13L12 10M12 13L12 16");
}

:global(.ipq1z-bjh) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

:global(.nd-3gubon) {
  cx: 12px;
  cy: 13px;
  r: 9px;
  opacity: var(--svg-opacity--0-5, 0.5);
}

:global(.pfllnjb4h) {
  stroke-linejoin: round;
  d: path("M20.5 4.5L16.5 2");
}

:global(.x43s2zn6y) {
  stroke-linejoin: round;
  d: path("M3.5 4.5L7.50002 2");
}

</style>
