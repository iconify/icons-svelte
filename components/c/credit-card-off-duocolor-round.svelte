<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="cl7qrcbzg"/><path class="zua1ymqxh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:credit-card-off-duocolor-round" {...props}></Icon>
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

:global(.zua1ymqxh) {
  d: path("M19.284 18.284A4 4 0 0 1 17 19H7a4 4 0 0 1-4-4V9c0-1.9 1.325-3.49 3.101-3.899M12 5h5a4 4 0 0 1 4 4v5M3 9h7m6 0h5");
}

</style>
