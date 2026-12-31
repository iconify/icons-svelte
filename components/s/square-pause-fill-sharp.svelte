<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ryc7mdbxt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:square-pause-fill-sharp" {...props}></Icon>
<style>
:global(.ryc7mdbxt) {
  fill: currentColor;
  d: path("M2 21V3a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1v18a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1m9-12a1 1 0 0 0-2 0v6a1 1 0 0 0 2 0Zm4 0a1 1 0 0 0-2 0v6a1 1 0 0 0 2 0Z");
}

</style>
