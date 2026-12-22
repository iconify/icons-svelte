<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="a6uki8byl"/><path class="yr5p7hbgi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:hiking-duocolor-sharp" {...props}></Icon>
<style>
:global(.a6uki8byl) {
  stroke-opacity: 0.4;
  d: path("M13 5a1 1 0 1 0 2 0a1 1 0 0 0-2 0");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.yr5p7hbgi) {
  d: path("M11 9H7v5h4zm0 5l2 3v4m-2-7l-3 7m3-11l3 3h3m0-3v11");
}

</style>
