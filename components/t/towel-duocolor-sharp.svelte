<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="i4ipbtb6x"/><path class="dsqq0xy2e"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:towel-duocolor-sharp" {...props}></Icon>
<style>
:global(.dsqq0xy2e) {
  d: path("M7 5v15h10V5M3 3v4m18-4v4M3 5h18");
}

:global(.i4ipbtb6x) {
  stroke-opacity: 0.4;
  d: path("M7 12h10M7 16h10");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
