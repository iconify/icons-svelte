<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="f23ig2q5w"/><path class="is_4m5cif"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:house-shield-duocolor-sharp" {...props}></Icon>
<style>
:global(.f23ig2q5w) {
  stroke-opacity: 0.4;
  d: path("M12 11q1.5 1 3 1v1c0 2-1 3-3 4c-2-1-3-2-3-4v-1q1.5 0 3-1");
}

:global(.is_4m5cif) {
  d: path("m12 3l8 7v11H4V10z");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
