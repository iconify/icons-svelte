<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z2stinwoh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:dot-fill-round" {...props}></Icon>
<style>
:global(.z2stinwoh) {
  fill: currentColor;
  d: path("M10 12a2 2 0 1 1 3.999-.001A2 2 0 0 1 10 12");
}

</style>
