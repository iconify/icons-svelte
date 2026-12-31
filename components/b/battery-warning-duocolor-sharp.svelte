<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="jyeouccqg"/><path class="rarvb4imk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:battery-warning-duocolor-sharp" {...props}></Icon>
<style>
:global(.jyeouccqg) {
  stroke-opacity: 0.4;
  d: path("M11 7v6m0 4h.01");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.rarvb4imk) {
  d: path("M7 7H3v10h4m8-10h3v10h-3m6-7v4");
}

</style>
