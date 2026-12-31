<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="trgohdbqq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:archive-fill-sharp" {...props}></Icon>
<style>
:global(.trgohdbqq) {
  fill: currentColor;
  d: path("M21 3a1 1 0 0 1 1 1v4a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V4a1 1 0 0 1 1-1Zm-1 8v9a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1v-9Zm-6 2h-4a1 1 0 0 0 0 2h4a1 1 0 0 0 0-2");
}

</style>
