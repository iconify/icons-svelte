<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="vkzxilboj"/><path class="zvu584zoh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:shoe-duocolor-sharp" {...props}></Icon>
<style>
:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.vkzxilboj) {
  stroke-opacity: 0.4;
  d: path("M21 15v3H3v-4");
}

:global(.zvu584zoh) {
  d: path("M3 14V7c2 2 4 2 6-1l6 5c3.5.5 6 1.5 6 4M11 8l-2 2m5 1l-2 2");
}

</style>
