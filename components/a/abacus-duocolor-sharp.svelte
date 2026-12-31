<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="ku-s6ie-c"/><path class="qbxs2vb8w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:abacus-duocolor-sharp" {...props}></Icon>
<style>
:global(.ku-s6ie-c) {
  stroke-opacity: 0.4;
  d: path("M8 5v2m0 0v2m4-4v2m0 0v2m0 4v2m0 0v2m4-4v2m0 0v2");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.qbxs2vb8w) {
  d: path("M4 3v18M20 3v18M3 21h18M4 7h16M4 15h16");
}

</style>
