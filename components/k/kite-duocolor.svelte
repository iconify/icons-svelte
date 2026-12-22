<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="mvv8hjb0d"/><path class="os7r4e7ek"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:kite-duocolor" {...props}></Icon>
<style>
:global(.mvv8hjb0d) {
  stroke-opacity: 0.4;
  d: path("M12 18c0 3 5 3 7 3");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.os7r4e7ek) {
  d: path("m17 13l-4.293 4.293a1 1 0 0 1-1.414 0L3.707 9.707a.82.82 0 0 1 .125-1.262l7.613-5.075a1 1 0 0 1 1.11 0l7.613 5.075a.82.82 0 0 1 .125 1.262zm-5-9v13M4 9h16");
}

</style>
