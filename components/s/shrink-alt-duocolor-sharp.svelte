<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="bkg8oqjka"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:shrink-alt-duocolor-sharp" {...props}></Icon>
<style>
:global(.bkg8oqjka) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M5 9h4V5m0 4L3 3m16 6h-4V5m0 4l6-6m-2 12h-4v4m0-4l6 6M5 15h4v4m0-4l-6 6");
}

</style>
