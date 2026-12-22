<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w1n8bxbfx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:towel-fill-sharp" {...props}></Icon>
<style>
:global(.w1n8bxbfx) {
  fill: currentColor;
  d: path("M4 3v1h16V3a1 1 0 0 1 2 0v4a1 1 0 0 1-2 0V6h-2v14a1 1 0 0 1-1 1H7a1 1 0 0 1-1-1V6H4v1a1 1 0 0 1-2 0V3a1 1 0 0 1 2 0m10 8h-4a1 1 0 0 0 0 2h4a1 1 0 0 0 0-2m0 4h-4a1 1 0 0 0 0 2h4a1 1 0 0 0 0-2");
}

</style>
