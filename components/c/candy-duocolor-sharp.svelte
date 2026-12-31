<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="d2js-bl9y"/><path class="bytjknwlg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:candy-duocolor-sharp" {...props}></Icon>
<style>
:global(.bytjknwlg) {
  d: path("M7 12a5 5 0 1 0 10 0a5 5 0 0 0-10 0");
}

:global(.d2js-bl9y) {
  stroke-opacity: 0.4;
  d: path("m15 8l1-5l5 5l-5 1m-7 7l-1 5l-5-5l5-1");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
