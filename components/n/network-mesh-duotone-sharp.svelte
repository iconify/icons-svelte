<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="qbnkcj3rv"/><path class="q48qwgbky"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:network-mesh-duotone-sharp" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.q48qwgbky) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 5a2 2 0 1 0 4 0a2 2 0 0 0-4 0m14 0a2 2 0 1 0 4 0a2 2 0 0 0-4 0m0 14a2 2 0 1 0 4 0a2 2 0 0 0-4 0M3 19a2 2 0 1 0 4 0a2 2 0 0 0-4 0M7 5h10m2 2v10m-2 2H7m-2-2V7m1.414-.586l11.172 11.172m0-11.172L6.414 17.586");
}

:global(.qbnkcj3rv) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 5a2 2 0 1 1 3.999-.001A2 2 0 0 1 3 5m14 0a2 2 0 1 1 3.999-.001A2 2 0 0 1 17 5M3 19a2 2 0 1 1 3.999-.001A2 2 0 0 1 3 19m14 0a2 2 0 1 1 3.999-.001A2 2 0 0 1 17 19");
}

</style>
