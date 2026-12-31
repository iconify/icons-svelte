<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="uvtlpe-0r"/><path class="qmns5hryc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:video-plus-duocolor-sharp" {...props}></Icon>
<style>
:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.qmns5hryc) {
  d: path("M3 6h12v12H3Zm12 4l6-3v10l-6-3");
}

:global(.uvtlpe-0r) {
  stroke-opacity: 0.4;
  d: path("M6 12h6M9 9v6");
}

</style>
