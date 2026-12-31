<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="z_ju2d98f"/><path class="yurqa7beg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:bucket-duotone-round" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.yurqa7beg) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M5 10h14l-1.552 8.537A3 3 0 0 1 14.496 21H9.504a3 3 0 0 1-2.952-2.463zm-2 0h18M5 10a7 7 0 0 1 14 0");
}

:global(.z_ju2d98f) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m19 10l-1.552 8.537A3 3 0 0 1 14.496 21H9.504a3 3 0 0 1-2.952-2.463L5 10Z");
}

</style>
