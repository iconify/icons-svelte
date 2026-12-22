<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="rbjq20bia"/><path class="i9b5p4bth"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:file-help-corner-duocolor-round" {...props}></Icon>
<style>
:global(.i9b5p4bth) {
  d: path("M13 3H9a4 4 0 0 0-4 4v10a4 4 0 0 0 4 4h4.293M13 3l6 6m-6-6v4a2 2 0 0 0 2 2h4");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.rbjq20bia) {
  stroke-opacity: 0.4;
  d: path("M16 16a2 2 0 1 1 2 2m0 3h.01");
}

</style>
