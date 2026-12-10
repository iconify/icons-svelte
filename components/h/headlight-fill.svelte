<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path clip-rule="evenodd" class="n4giwhryb"/><path class="j7f0v7boe"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:headlight-fill" {...props}></Icon>
<style>
:global(.j7f0v7boe) {
  d: path("M2 7H8M2 12H8M2 17H8");
}

:global(.n4giwhryb) {
  fill: currentColor;
  fill-rule: evenodd;
  d: path("M20.364 5.636C21.9916 7.264 23 9.515 23 12C23 16.971 18.9706 21 14 21C12.3431 21 11 19.657 11 18V6C11 4.343 12.3431 3 14 3C16.485 3 18.7364 4.008 20.364 5.636Z");
  stroke: none;
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
