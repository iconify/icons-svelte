<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="yzj554byg"/><path class="bn9jzxb_y"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:inbox-duocolor-sharp" {...props}></Icon>
<style>
:global(.bn9jzxb_y) {
  d: path("m3 12l3-8h12l3 8v8H3z");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.yzj554byg) {
  stroke-opacity: 0.4;
  d: path("M3 12h5l2 2h4l2-2h5");
}

</style>
