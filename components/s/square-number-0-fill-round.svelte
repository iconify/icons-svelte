<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="im3qbzw-t"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:square-number-0-fill-round" {...props}></Icon>
<style>
:global(.im3qbzw-t) {
  fill: currentColor;
  d: path("M2 7a5 5 0 0 1 5-5h10a5 5 0 0 1 5 5v10a5 5 0 0 1-1.464 3.536A5 5 0 0 1 17 22H7a5 5 0 0 1-5-5Zm13 8V9a3 3 0 1 0-6 0v6a3 3 0 1 0 6 0m-2-6v6a1 1 0 0 1-2 0V9a1 1 0 0 1 2 0");
}

</style>
