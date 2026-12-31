<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="r84o0gbtj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:soap-dispenser-fill" {...props}></Icon>
<style>
:global(.r84o0gbtj) {
  fill: currentColor;
  d: path("M13 2a3 3 0 0 1 3 3a1 1 0 0 1-2 0a.997.997 0 0 0-1-1v2a2 2 0 0 1 2 2a3 3 0 0 1 3 3v8a3 3 0 0 1-3 3H9a3 3 0 0 1-3-3v-8a3 3 0 0 1 3-3a2 2 0 0 1 2-2V4H9a1 1 0 0 1 0-2Z");
}

</style>
