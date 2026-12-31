<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="b2pj66mnh"/><path class="xdo1io1wx"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:hospital-bed-duocolor-sharp" {...props}></Icon>
<style>
:global(.b2pj66mnh) {
  stroke-opacity: 0.4;
  d: path("M14 3v4m-2-2h4");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.xdo1io1wx) {
  d: path("M3 7v14m0-10h18v10M3 18h18M7 11v7");
}

</style>
