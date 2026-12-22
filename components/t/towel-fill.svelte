<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f0w3ke8ph"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:towel-fill" {...props}></Icon>
<style>
:global(.f0w3ke8ph) {
  fill: currentColor;
  d: path("M4 3v1h16V3a1 1 0 0 1 2 0v4a1 1 0 0 1-2 0V6h-2v12a3 3 0 0 1-3 3H9a3 3 0 0 1-3-3V6H4v1a1 1 0 0 1-2 0V3a1 1 0 0 1 2 0m10 8h-4a1 1 0 0 0 0 2h4a1 1 0 0 0 0-2m0 4h-4a1 1 0 0 0 0 2h4a1 1 0 0 0 0-2");
}

</style>
