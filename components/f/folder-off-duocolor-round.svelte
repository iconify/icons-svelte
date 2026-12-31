<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="p52u7fomt"/><path class="ii5svibnw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:folder-off-duocolor-round" {...props}></Icon>
<style>
:global(.ii5svibnw) {
  d: path("M12 6h5a4 4 0 0 1 4 4v6m-2.354 3.646A4 4 0 0 1 17 20H7a4 4 0 0 1-4-4V6c0-.552.224-1.052.586-1.414M9 4h1l2 2");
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
