<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="mr7xvbbvy"/><path class="sdrztsbay"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:lungs-duotone-round" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.mr7xvbbvy) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M9 8v10a3 3 0 1 1-6 0c0-5 1-9 3-11c1-1 3-1 3 1m6 0c0-2 2-2 3-1c2 2 3 6 3 11a3 3 0 1 1-6 0Z");
}

:global(.sdrztsbay) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M9 8v10a3 3 0 0 1-6 0c0-5 1-9 3-11c1-1 3-1 3 1m6 0v10a3 3 0 0 0 6 0c0-5-1-9-3-11c-1-1-3-1-3 1m-3-5v6a3 3 0 0 1-3 3m3-3a3 3 0 0 0 3 3");
}

</style>
