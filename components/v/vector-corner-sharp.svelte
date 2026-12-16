<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="mjl3jkbrn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:vector-corner-sharp" {...props}></Icon>
<style>
:global(.mjl3jkbrn) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M9 5L15 5L15 11L9 11L9 5ZM9 10L1.7933 19.3912M15 10L22.2067 19.3912");
}

</style>
