<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="jgy3lkbyr"/><path class="qtxprobbv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:glass-circle-sharp-two-tone" {...props}></Icon>
<style>
:global(.gp_8x1bzb) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.jgy3lkbyr) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M23 14.5C23 19.1944 19.1944 23 14.5 23C9.8056 23 6 19.1944 6 14.5C6 9.8056 9.8056 6 14.5 6C19.1944 6 23 9.8056 23 14.5Z");
  stroke: none;
}

:global(.qtxprobbv) {
  d: path("M16 7.1515L16 2L2 2L2 16L7.1515 16M22 14.5C22 18.6421 18.6421 22 14.5 22C10.3579 22 7 18.6421 7 14.5C7 10.3579 10.3579 7 14.5 7C18.6421 7 22 10.3579 22 14.5ZM16 10.7583L16 16L10.7583 16");
}

</style>
