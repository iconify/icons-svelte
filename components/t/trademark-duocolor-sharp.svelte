<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="e8tx7gb8f"/><path class="ef1_6_uae"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:trademark-duocolor-sharp" {...props}></Icon>
<style>
:global(.e8tx7gb8f) {
  stroke-opacity: 0.4;
  d: path("M13 16V8l4 4l4-4v8");
}

:global(.ef1_6_uae) {
  d: path("M3 8h6M6 8v8");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
