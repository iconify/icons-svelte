<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s0phu2bbs"><path class="ci6c33k8o"/><path class="d_4em7-ou"/><path class="k9u7_xb8c"/><path class="t6k3bm-ng"/><path class="d7liw45th"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:moonlight-duotone-bold" {...props}></Icon>
<style>
:global(.ci6c33k8o) {
  fill: currentColor;
  d: path("M17 3a7 7 0 1 0 0 12 5.5 5.5 0 0 1 0 -12");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

:global(.d_4em7-ou) {
  d: path("M17 3a7 7 0 1 0 0 12 5.5 5.5 0 0 1 0 -12");
}

:global(.d7liw45th) {
  d: path("m17 17 3 3");
}

:global(.k9u7_xb8c) {
  d: path("m8 17 -3 3");
}

:global(.s0phu2bbs) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2-5px, 2.5px);
}

:global(.t6k3bm-ng) {
  d: path("M13 17v4");
}

</style>
