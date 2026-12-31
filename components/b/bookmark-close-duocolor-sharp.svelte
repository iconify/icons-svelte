<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="b24i2e9uj"/><path class="wkt6dcbza"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:bookmark-close-duocolor-sharp" {...props}></Icon>
<style>
:global(.b24i2e9uj) {
  stroke-opacity: 0.4;
  d: path("m10 8l4 4m0-4l-4 4");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.wkt6dcbza) {
  d: path("M12 4h6v16l-6-4l-6 4V4z");
}

</style>
