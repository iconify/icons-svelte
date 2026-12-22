<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="v4l8xqbvq"/><path class="izkj1ebzd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:file-clock-corner-duocolor-sharp" {...props}></Icon>
<style>
:global(.izkj1ebzd) {
  d: path("M13 3H5v18h5.25M13 3l6 6m-6-6v6h6");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.v4l8xqbvq) {
  stroke-opacity: 0.4;
  d: path("M14 18a4 4 0 1 0 8 0a4 4 0 0 0-8 0m4-1v1h1");
}

</style>
