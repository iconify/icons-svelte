<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="lon2yqb-x"/><path class="d-2qcu7tc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:pentagon-help-duotone-sharp" {...props}></Icon>
<style>
:global(.d-2qcu7tc) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m12 3l9 7l-3 11H6L3 10zm-2 9a2 2 0 1 1 2 2m0 3h.01");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.lon2yqb-x) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m12 3l9 7l-3 11H6L3 10Z");
}

</style>
