<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="kfvf8rafh"/><path class="bzp0z1r8i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:file-share-corner-duocolor-round" {...props}></Icon>
<style>
:global(.bzp0z1r8i) {
  d: path("M13 3H9a4 4 0 0 0-4 4v10a4 4 0 0 0 4 4h2m8-10V9m-6-6l6 6m-6-6v4a2 2 0 0 0 2 2h4");
}

:global(.kfvf8rafh) {
  stroke-opacity: 0.4;
  d: path("M17 15h4v4m0-4l-6 6");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
