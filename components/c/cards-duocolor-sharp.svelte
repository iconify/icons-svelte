<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="rk7i5qwxk"/><path class="mjs_0_bsk"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:cards-duocolor-sharp" {...props}></Icon>
<style>
:global(.mjs_0_bsk) {
  d: path("M3 8h11v13H3Z");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.rk7i5qwxk) {
  stroke-opacity: 0.4;
  d: path("M10.214 3L21 5.157l-2.55 12.748");
}

</style>
