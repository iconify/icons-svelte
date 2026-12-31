<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="cl7qrcbzg"/><path class="btmvorbqc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:credit-card-off-duocolor-sharp" {...props}></Icon>
<style>
:global(.btmvorbqc) {
  d: path("M20 19H3V5h3m6 0h9v9M3 9h7m6 0h5");
}

:global(.cl7qrcbzg) {
  stroke-opacity: 0.4;
  d: path("M7 15h4M3 2l19 19");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
