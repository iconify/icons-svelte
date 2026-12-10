<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s0phu2bbs"><path class="su9t5qbqy"/><path class="nm1j_m59p"/><path class="wcux9_bhq"/><path class="ueb1r-kly"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:wind-warning-duotone-bold" {...props}></Icon>
<style>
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

:global(.ueb1r-kly) {
  d: path("M5 15.5h14");
}

:global(.wcux9_bhq) {
  d: path("M7 11.5h10");
}

</style>
