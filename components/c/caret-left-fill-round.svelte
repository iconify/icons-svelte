<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cwtn4b8sp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:caret-left-fill-round" {...props}></Icon>
<style>
:global(.cwtn4b8sp) {
  fill: currentColor;
  d: path("M15 9v6a1.416 1.416 0 0 1-2.414 1L10 13.414a2 2 0 0 1 0-2.828L12.586 8A1.416 1.416 0 0 1 15 9");
}

</style>
