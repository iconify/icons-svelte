<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="vo6_vyboh"/><path class="yhpitcsjm"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:milk-duotone-round" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.vo6_vyboh) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m17 6l3 4v9a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2v-9l3-4V5a2 2 0 0 1 2-2h6a2 2 0 0 1 2 2Z");
}

:global(.yhpitcsjm) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m17 6l3 4v9a2 2 0 0 1-2 2H6a2 2 0 0 1-2-2v-9l3-4V5a2 2 0 0 1 2-2h6a2 2 0 0 1 2 2zM7 6l3 4v11m0-11h10m-5 3s-2 1.5-2 3a2 2 0 1 0 4 0c0-1.5-2-3-2-3");
}

</style>
