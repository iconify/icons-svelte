<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="qifld7tzw"/><path class="kqwv9qbdv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:flag-off-duocolor-round" {...props}></Icon>
<style>
:global(.kqwv9qbdv) {
  d: path("M5.435 3.435q-.7.2-1.435.565v11c5.22-2.61 8.926 1.592 13.753.753M20 12V4c-3 1.5-5.5.75-8 0");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.qifld7tzw) {
  stroke-opacity: 0.4;
  d: path("M4 15v6M4 2l16 16");
}

</style>
