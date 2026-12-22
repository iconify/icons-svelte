<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r3q0pbcmc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:window-minus-corner-fill-sharp" {...props}></Icon>
<style>
:global(.r3q0pbcmc) {
  fill: currentColor;
  d: path("M2 20V4a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1v9a1 1 0 0 1-2 0V9H4v10h7.535a1 1 0 0 1 0 2H3a1 1 0 0 1-1-1m13-4h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
