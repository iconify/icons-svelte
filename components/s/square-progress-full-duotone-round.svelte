<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="tqq3xt6cq"/><path class="dcjxj-rky"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:square-progress-full-duotone-round" {...props}></Icon>
<style>
:global(.dcjxj-rky) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 7a4 4 0 0 1 4-4h10a4 4 0 0 1 4 4v10a4 4 0 0 1-4 4H7a4 4 0 0 1-4-4Zm4 5a5 5 0 1 0 10 0a5 5 0 0 0-10 0");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.tqq3xt6cq) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M12 17a5 5 0 1 1 .001-10.001A5 5 0 0 1 12 17");
}

</style>
