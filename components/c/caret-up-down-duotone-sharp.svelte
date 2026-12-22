<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="w5l9wy64o"/><path class="bh2bal48z"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:caret-up-down-duotone-sharp" {...props}></Icon>
<style>
:global(.bh2bal48z) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m8 10l4-4l4 4zm0 4h8l-4 4z");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.w5l9wy64o) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m12 6l4 4H8Zm0 12l-4-4h8Z");
}

</style>
