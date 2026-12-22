<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xkv4hrb8a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:window-minus-corner-fill-round" {...props}></Icon>
<style>
:global(.xkv4hrb8a) {
  fill: currentColor;
  d: path("M2 16V8a5 5 0 0 1 5-5h10a5 5 0 0 1 5 5v5a1 1 0 0 1-2 0V9H4v7a3 3 0 0 0 3 3h4.535a1 1 0 0 1 0 2H7a5 5 0 0 1-5-5m13 0h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
