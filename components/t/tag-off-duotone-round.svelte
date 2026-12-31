<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="t-gqqn1px"/><path class="gaowlcbuz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:tag-off-duotone-round" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.gaowlcbuz) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m8 16l-3-3c-.64-.64-1-1.72-1-3V8a4 4 0 0 1 4-4h2c1.28 0 2.36.36 3 1l3 3m2.236 3.764A4.23 4.23 0 0 1 17 15l-2 2a4.23 4.23 0 0 1-3.236 1.236M8 9a1 1 0 1 0 2 0a1 1 0 0 0-2 0M2 22L22 2");
}

:global(.t-gqqn1px) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m16 8l-8 8l-3-3c-.768-.77-1-1.95-1-3V8a4 4 0 0 1 4-4h2c1.05 0 2.23.232 3 1Z");
}

</style>
