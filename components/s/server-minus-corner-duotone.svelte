<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="ekc7k4duj"/><path class="vqj3m4b-g"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:server-minus-corner-duotone" {...props}></Icon>
<style>
:global(.ekc7k4duj) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M21 6v2a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2m-9.465 14H5a2 2 0 0 1-2-2v-2a2 2 0 0 1 2-2h6.535v1a3.99 3.99 0 0 0 0 4.011Z");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.vqj3m4b-g) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 4h7a2 2 0 0 1 2 2v2a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V6a2 2 0 0 1 2-2zm-.465 16H5a2 2 0 0 1-2-2v-2a2 2 0 0 1 2-2h6.535M7 7zm0 10zm8 0h6");
}

</style>
