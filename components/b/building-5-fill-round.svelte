<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zekeddiwr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:building-5-fill-round" {...props}></Icon>
<style>
:global(.zekeddiwr) {
  fill: currentColor;
  d: path("M21 22H3a1 1 0 0 1 0-2h1V7a5 5 0 0 1 5-5h6a5 5 0 0 1 5 5v13h1a1 1 0 0 1 0 2M10 7H9a1 1 0 0 0 0 2h1a1 1 0 0 0 0-2m5 0h-1a1 1 0 0 0 0 2h1a1 1 0 0 0 0-2m-6 4a1 1 0 0 0 0 2h1a1 1 0 0 0 0-2Zm6 0h-1a1 1 0 0 0 0 2h1a1 1 0 0 0 0-2m-6 4a1 1 0 0 0 0 2h1a1 1 0 0 0 0-2Zm6 0h-1a1 1 0 0 0 0 2h1a1 1 0 0 0 0-2");
}

</style>
