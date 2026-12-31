<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="cl7qrcbzg"/><path class="nscv0ebmq"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:credit-card-off-duocolor" {...props}></Icon>
<style>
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

:global(.nscv0ebmq) {
  d: path("M19.823 18.823c-.25.114-.53.177-.823.177H5a2 2 0 0 1-2-2V7a2 2 0 0 1 2-2h1m6 0h7a2 2 0 0 1 2 2v7M3 9h7m6 0h5");
}

</style>
