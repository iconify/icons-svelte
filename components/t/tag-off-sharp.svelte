<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zpvk-1brd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:tag-off-sharp" {...props}></Icon>
<style>
:global(.zpvk-1brd) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m8 16l-4-4V4h8l4 4m3 3l1 1l-8 8l-1-1M8 9a1 1 0 1 0 2 0a1 1 0 0 0-2 0M2 22L22 2");
}

</style>
