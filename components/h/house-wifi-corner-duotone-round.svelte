<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="a3cm3kyhz"/><path class="n0_ognypk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:house-wifi-corner-duotone-round" {...props}></Icon>
<style>
:global(.a3cm3kyhz) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m9.68 17.24l1.152 1.728c.11.165.169.356.168.555V21H8a4 4 0 0 1-4-4v-5.185a4 4 0 0 1 1.366-3.01l4-3.5a4 4 0 0 1 5.268 0l4 3.5q.072.062.139.128l-.688.715a10.42 10.42 0 0 0-7.588 2.225a4 4 0 0 0-1.457 2.524a4 4 0 0 0 .637 2.839Z");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.n0_ognypk) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11 21H8a4 4 0 0 1-4-4v-5.185a4 4 0 0 1 1.366-3.01l4-3.5a4 4 0 0 1 5.268 0l4 3.5q.072.062.139.128M15 18a2.83 2.83 0 0 1 4 0m-6-3a6.4 6.4 0 0 1 8 0m-4 6h.01");
}

</style>
