<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="e69av3ndh"/><path class="cup1vgz4n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:chat-minus-corner-duotone-sharp" {...props}></Icon>
<style>
:global(.cup1vgz4n) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11 17H7l-4 4V3h18v10m-6 4h6");
}

:global(.e69av3ndh) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M11 17H7l-4 4V3h18v10h-6a3.99 3.99 0 0 0-4 3.979Z");
}

:global(.ft5dv1b6b) {
  fill: none;
}

</style>
