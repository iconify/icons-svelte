<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="k84k8kbft"/><path class="c95b_ey7h"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:code-alt-duocolor-round" {...props}></Icon>
<style>
:global(.c95b_ey7h) {
  d: path("m17 7l5 5l-5 5M7 17l-5-5l5-5");
}

:global(.k84k8kbft) {
  stroke-opacity: 0.4;
  d: path("m14 3l-4 18");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
