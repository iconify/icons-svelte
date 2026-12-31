<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="zk9pwx92l"/><path class="bcrqezb5d"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:camera-switch-duocolor-sharp" {...props}></Icon>
<style>
:global(.bcrqezb5d) {
  d: path("M3 7h4l3-3h4l3 3h4v13H3z");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.zk9pwx92l) {
  stroke-opacity: 0.4;
  d: path("M15 15a3.605 3.605 0 0 1-6 0m2 0H9v2m0-6a3.605 3.605 0 0 1 6 0m-2 0h2V9");
}

</style>
