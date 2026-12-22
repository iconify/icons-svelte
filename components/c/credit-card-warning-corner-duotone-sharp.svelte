<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="bv_k23ufg"/><path class="ft2bbmbxc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:credit-card-warning-corner-duotone-sharp" {...props}></Icon>
<style>
:global(.bv_k23ufg) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M21 11.535h-1A4 4 0 0 0 14 15v4H3V5h18Z");
}

:global(.ft2bbmbxc) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M14 19H3V5h18v6.535M3 9h18M7 15h4m7 0v3m0 3h.01");
}

:global(.ft5dv1b6b) {
  fill: none;
}

</style>
