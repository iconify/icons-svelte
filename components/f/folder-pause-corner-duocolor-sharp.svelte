<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="sdo46rbxu"/><path class="h2da_vb2o"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:folder-pause-corner-duocolor-sharp" {...props}></Icon>
<style>
:global(.h2da_vb2o) {
  d: path("M12 20H3V4h7l2 2h9v5");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.sdo46rbxu) {
  stroke-opacity: 0.4;
  d: path("M16 15v6m4-6v6");
}

</style>
