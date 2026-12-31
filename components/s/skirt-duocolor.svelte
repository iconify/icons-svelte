<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="zobnb07-j"/><path class="roi9k16cn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:skirt-duocolor" {...props}></Icon>
<style>
:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.roi9k16cn) {
  d: path("m17 8l3.368 10.103A1.442 1.442 0 0 1 19 20H5a1.442 1.442 0 0 1-1.368-1.897L7 8m3 0L9 20m5-12l1 12");
}

:global(.zobnb07-j) {
  stroke-opacity: 0.4;
  d: path("M7 8V6a2 2 0 0 1 2-2h6a2 2 0 0 1 2 2v2M7 8h10");
}

</style>
