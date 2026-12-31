<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="wpqtoh2yh"/><path class="n-ycpp9kb"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:bomb-duocolor-sharp" {...props}></Icon>
<style>
:global(.n-ycpp9kb) {
  d: path("M16 11a6.708 6.708 0 1 1-3-3l2-2l3 3Zm-9 3a3 3 0 0 1 3-3");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.wpqtoh2yh) {
  stroke-opacity: 0.4;
  d: path("M16.5 7.5L19 5V3h2");
}

</style>
