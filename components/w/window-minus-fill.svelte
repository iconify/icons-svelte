<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yqg-uhcgo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:window-minus-fill" {...props}></Icon>
<style>
:global(.yqg-uhcgo) {
  fill: currentColor;
  d: path("M22 7H2V6a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3Zm0 2v9a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3V9Zm-7 5H9a1 1 0 0 0 0 2h6a1 1 0 0 0 0-2");
}

</style>
