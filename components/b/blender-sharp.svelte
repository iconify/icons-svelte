<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vr3n8zbbo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:blender-sharp" {...props}></Icon>
<style>
:global(.vr3n8zbbo) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M8 4h12l-2 10h-8zm1 10h10v7H9Zm5 4h.01M13 4V3h2v1M9 9H4V4h6");
}

</style>
