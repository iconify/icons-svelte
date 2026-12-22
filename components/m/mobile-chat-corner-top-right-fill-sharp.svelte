<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zbkip-bmy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:mobile-chat-corner-top-right-fill-sharp" {...props}></Icon>
<style>
:global(.zbkip-bmy) {
  fill: currentColor;
  d: path("M10 3v8c0 .796.316 1.56.88 2.122c.563.563 1.32.879 2.116.878H13a1 1 0 0 1 1 1v6a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V3a1 1 0 0 1 1-1h6a1 1 0 0 1 1 1m3.707 8.707A1 1 0 0 1 12 11V3a1 1 0 0 1 1-1h8a1 1 0 0 1 1 1v5a1 1 0 0 1-1 1h-4.586Z");
}

</style>
