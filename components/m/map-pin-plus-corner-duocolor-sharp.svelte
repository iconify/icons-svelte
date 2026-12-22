<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="h7-t2qbtf"/><path class="qpcf19njp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:map-pin-plus-corner-duocolor-sharp" {...props}></Icon>
<style>
:global(.h7-t2qbtf) {
  stroke-opacity: 0.4;
  d: path("M15 18h6m-3-3v6");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.qpcf19njp) {
  d: path("M9.715 20.806C6.753 18.748 3 14.843 3 10a7 7 0 1 1 14 0q0 .458-.044.905M8 9a2 2 0 1 0 3.999.001A2 2 0 0 0 8 9");
}

</style>
