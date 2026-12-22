<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="xjoen_btq"/><path class="evck8_b0g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:calendar-dot-corner-duocolor-sharp" {...props}></Icon>
<style>
:global(.evck8_b0g) {
  d: path("M11.291 21H4V5h16v6.071M4 9h16M8 3v2m8-2v2");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.xjoen_btq) {
  stroke-opacity: 0.4;
  d: path("M15 18a3 3 0 1 0 6 0a3 3 0 0 0-6 0");
}

</style>
