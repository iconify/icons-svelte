<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="sdebrum3m"/><path class="anp6h7hyp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:list-close-duocolor-sharp" {...props}></Icon>
<style>
:global(.anp6h7hyp) {
  d: path("M3 6h11M3 11h9m-9 5h7");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.sdebrum3m) {
  stroke-opacity: 0.4;
  d: path("m16 13l4 4m0-4l-4 4");
}

</style>
