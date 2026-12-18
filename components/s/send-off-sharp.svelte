<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x75dipbgo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:send-off-sharp" {...props}></Icon>
<style>
:global(.x75dipbgo) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M17.4336 17.4336L16.0826 22L10.369 13.631L2 7.9174L6.5664 6.5664M9.9093 5.5773L22 2L18.4227 14.0907M10.369 13.631L12 12M13.8284 10.1716L22 2M1.7071 1.7071L22.2929 22.2929");
}

</style>
