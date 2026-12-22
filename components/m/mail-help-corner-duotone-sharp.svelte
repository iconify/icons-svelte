<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="r_219ab5a"/><path class="q460_wsml"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:mail-help-corner-duotone-sharp" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.q460_wsml) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12.493 19H3V5h18v6M3 5l6 6h6l6-6m-5 11a2 2 0 1 1 2 2m0 3h.01");
}

:global(.r_219ab5a) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 5h18v6h-6.328A6 6 0 0 0 12 15.936a3.8 3.8 0 0 0 .282 1.551l.211.529V19H3Z");
}

</style>
