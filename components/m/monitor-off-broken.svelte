<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="uhm8-9b4r"/><path class="b8xgsabgj"/><path class="v0duv6bsv"/><path class="kva043bzk"/><path class="w9gt9bbvf"/><path class="v33w79umy"/><path class="drch_4b_l"/><path class="ayo73pbzj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="solar:monitor-off-broken" {...props}></Icon>
<style>
:global(.ayo73pbzj) {
  d: path("M2 2L22 22");
}

:global(.b8xgsabgj) {
  d: path("M20.1564 16.7006C20.5429 16.5713 20.8565 16.3863 21.1215 16.1213C22.0002 15.2426 22.0002 13.8284 22.0002 11V10C22.0002 6.2288 22.0002 4.3431 20.8286 3.1716C19.6674 2.0103 17.8046 2.0001 14.0996 2");
}

:global(.drch_4b_l) {
  d: path("M12.9999 13H2.01732");
}

:global(.hntgybcog) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

:global(.kva043bzk) {
  d: path("M16 22H8");
}

:global(.uhm8-9b4r) {
  d: path("M3.1716 3.17163C2 4.34313 2 6.22883 2 10V11C2 13.8284 2 15.2426 2.8787 16.1213C3.7574 17 5.1716 17 8 17H16C16.3542 17 16.6868 17 16.9983 16.9983");
}

:global(.v0duv6bsv) {
  d: path("M10.9004 2H10.0004C8.11032 2 6.69382 2 5.60352 2.1475");
}

:global(.v33w79umy) {
  d: path("M21.9829 13H16.4551");
}

:global(.w9gt9bbvf) {
  d: path("M12 17V22");
}

</style>
