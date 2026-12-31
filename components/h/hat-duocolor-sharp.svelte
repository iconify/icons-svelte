<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="ka5fcpb0u"/><path class="ewaljnb3f"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:hat-duocolor-sharp" {...props}></Icon>
<style>
:global(.ewaljnb3f) {
  d: path("M6 12.64L8 6l4 2l4-2l2 6.64");
}

:global(.ka5fcpb0u) {
  stroke-opacity: 0.4;
  d: path("M12 12c5 0 9 1 9 3s-4 3-9 3s-9-1-9-3s4-3 9-3");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
