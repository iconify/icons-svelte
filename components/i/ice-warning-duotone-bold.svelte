<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s0phu2bbs"><path class="su9t5qbqy"/><path class="nm1j_m59p"/><path class="mm71im9oq"/><path class="i8vylwb1k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:ice-warning-duotone-bold" {...props}></Icon>
<style>
:global(.i8vylwb1k) {
  d: path("M15 12v5m-2.5 0 5 -5");
}

:global(.mm71im9oq) {
  d: path("M9 10v5m-2.5 0 5 -5");
}

:global(.nm1j_m59p) {
  d: path("m12 2 9.5 16.5h-19Z");
}

:global(.s0phu2bbs) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2-5px, 2.5px);
}

:global(.su9t5qbqy) {
  fill: currentColor;
  d: path("m12 2 9.5 16.5h-19Z");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

</style>
