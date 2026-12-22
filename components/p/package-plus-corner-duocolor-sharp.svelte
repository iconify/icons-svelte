<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="h7-t2qbtf"/><path class="qlg42vbbo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:package-plus-corner-duocolor-sharp" {...props}></Icon>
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

:global(.qlg42vbbo) {
  d: path("M4 8v12h7.127M20 11.127V8M4 8l2-4h12l2 4M4 8h16");
}

</style>
