<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zzqxqmx8u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:password-duotone-round" {...props}></Icon>
<style>
:global(.zzqxqmx8u) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M7 5v8M4 7l6 4m0-4l-6 4m13-6v8m-3-6l6 4m0-4l-6 4M3 19h18");
}

</style>
