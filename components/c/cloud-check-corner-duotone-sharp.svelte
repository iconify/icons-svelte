<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="drfu5jbxw"/><path class="k38ybab2l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:cloud-check-corner-duotone-sharp" {...props}></Icon>
<style>
:global(.drfu5jbxw) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M18 11h-1l-3.861 3.453A4 4 0 0 0 11.121 19H7A5 5 0 0 1 7 9c2-7 11-6 11 2");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.k38ybab2l) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11 19H7A5 5 0 0 1 7 9c2-7 11-6 11 2m-3 7l2 2l4-4");
}

</style>
