<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="kxc91hwku"/><path class="iylaidbqr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:headphones-off-duocolor-sharp" {...props}></Icon>
<style>
:global(.iylaidbqr) {
  d: path("M5 12a7 7 0 0 1 12.425-4.425M6 19H3v-7h5v5m11-5h2v7h-5v-4");
}

:global(.kxc91hwku) {
  stroke-opacity: 0.4;
  d: path("M3 22L22 3");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
