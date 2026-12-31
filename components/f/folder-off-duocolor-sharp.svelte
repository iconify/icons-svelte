<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="p52u7fomt"/><path class="kdfu74txo"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:folder-off-duocolor-sharp" {...props}></Icon>
<style>
:global(.kdfu74txo) {
  d: path("M12 6h9v10m-2 4H3V4m6 0h1l2 2");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.p52u7fomt) {
  stroke-opacity: 0.4;
  d: path("m2 3l19 19");
}

</style>
