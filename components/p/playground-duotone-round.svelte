<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="izjrqqf0w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:playground-duotone-round" {...props}></Icon>
<style>
:global(.izjrqqf0w) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 3v18M9 3v18M3 9h6m-6 4h6m-6 4h6M9 5c5 0 5 4 6 8s1 8 6 8");
}

</style>
