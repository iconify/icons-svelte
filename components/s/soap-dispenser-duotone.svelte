<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="jup-cqbmf"/><path class="bhhl32h0f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:soap-dispenser-duotone" {...props}></Icon>
<style>
:global(.bhhl32h0f) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M7 11a2 2 0 0 1 2-2h6a2 2 0 0 1 2 2v8a2 2 0 0 1-2 2H9a2 2 0 0 1-2-2Zm3-2V8a1 1 0 0 1 1-1h2a1 1 0 0 1 1 1v1m-2-2V3M9 3h4a2 2 0 0 1 2 2");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.jup-cqbmf) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M10 9V8a1 1 0 0 1 1-1h2a1 1 0 0 1 1 1v1h1a2 2 0 0 1 2 2v8a2 2 0 0 1-2 2H9a2 2 0 0 1-2-2v-8a2 2 0 0 1 2-2Z");
}

</style>
