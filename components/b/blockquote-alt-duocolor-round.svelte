<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="vpbntxbes"/><path class="eol5eyb-i"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:blockquote-alt-duocolor-round" {...props}></Icon>
<style>
:global(.eol5eyb-i) {
  d: path("M15 7h6m-6 4h6M3 15h18M3 19h18");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.vpbntxbes) {
  stroke-opacity: 0.4;
  d: path("M3 9h1a1 1 0 1 1-1 1V7a2 2 0 0 1 2-2m4 4h1a1 1 0 1 1-1 1V7a2 2 0 0 1 2-2");
}

</style>
