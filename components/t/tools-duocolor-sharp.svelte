<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="v4jf678xn"/><path class="n3g_c5bzh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:tools-duocolor-sharp" {...props}></Icon>
<style>
:global(.n3g_c5bzh) {
  d: path("M10 9a4.743 4.743 0 0 1 6-6l-2 2l3 3l2-2a4.743 4.743 0 0 1-6 6l-6 6a2.121 2.121 0 1 1-3-3Z");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.v4jf678xn) {
  stroke-opacity: 0.4;
  d: path("m3 3l3 3m12 9l2 2a2.121 2.121 0 1 1-3 3l-2-2Z");
}

</style>
