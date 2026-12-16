<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="d1g_ejb3z"/><path class="tgek1tb2w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:clock-z-sharp-duotone" {...props}></Icon>
<style>
:global(.d1g_ejb3z) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M12 1C12.5523 1 13 1.4477 13 2L13 8C13 9.6569 14.3431 11 16 11L22 11C22.5523 11 23 11.4477 23 12C23 18.0751 18.0751 23 12 23C5.9249 23 1 18.0751 1 12C1 5.9249 5.9249 1 12 1Z");
  stroke: none;
}

:global(.gp_8x1bzb) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.tgek1tb2w) {
  d: path("M12 18.5L12 12L8.4855 6.1425M15 2L22 2L16 8L23 8");
}

</style>
