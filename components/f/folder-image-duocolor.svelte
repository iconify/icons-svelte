<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="oj-n9njrk"/><path class="jo0wmwbub"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:folder-image-duocolor" {...props}></Icon>
<style>
:global(.jo0wmwbub) {
  d: path("M12 6h7a2 2 0 0 1 2 2v10a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h5z");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.oj-n9njrk) {
  stroke-opacity: 0.4;
  d: path("m3 18l3-3a1.414 1.414 0 0 1 2 0l1 1a1.414 1.414 0 0 0 2 0l3-3a1.414 1.414 0 0 1 2 0l5 5M7 10a1 1 0 1 0 2 0a1 1 0 0 0-2 0");
}

</style>
