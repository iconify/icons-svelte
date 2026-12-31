<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="uvgm_3bus"/><path class="q98yrkbou"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:drafting-compass-duotone-sharp" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.q98yrkbou) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 5a2 2 0 1 0 4 0a2 2 0 0 0-4 0m1 2L4 21m9-14l7 14M4 9a8.94 8.94 0 0 0 4 4m0 0a8.94 8.94 0 0 0 8 0m0 0a8.94 8.94 0 0 0 4-4");
}

:global(.uvgm_3bus) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M12 7a2 2 0 1 1-.001-3.999A2 2 0 0 1 12 7");
}

</style>
