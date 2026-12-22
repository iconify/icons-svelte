<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ttwn8cbeh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:image-edit-corner-sharp" {...props}></Icon>
<style>
:global(.ttwn8cbeh) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 21H3V3h18v7.535M3 16l5-5l3.672 3.672M12 8a1 1 0 1 0 2 0a1 1 0 0 0-2 0m2 13v-3l4-4l3 3l-4 4Z");
}

</style>
