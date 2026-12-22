<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="rbjq20bia"/><path class="rffxeigwu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:chat-help-corner-duocolor-sharp" {...props}></Icon>
<style>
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

:global(.rffxeigwu) {
  d: path("M12 17H7l-4 4V3h18v7.343");
}

</style>
