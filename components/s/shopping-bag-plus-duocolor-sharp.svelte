<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="mkz22f2th"/><path class="ez97pegmj"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:shopping-bag-plus-duocolor-sharp" {...props}></Icon>
<style>
:global(.ez97pegmj) {
  d: path("M5 7h14v14H5Zm3 0a4 4 0 1 1 8 0");
}

:global(.mkz22f2th) {
  stroke-opacity: 0.4;
  d: path("M9 14h6m-3-3v6");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
