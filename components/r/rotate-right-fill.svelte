<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="br29vfbbp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:rotate-right-fill" {...props}></Icon>
<style>
:global(.br29vfbbp) {
  fill: currentColor;
  d: path("m9.707 2.293l3 3a1 1 0 0 1 0 1.414l-3 3a.999.999 0 1 1-1.414-1.414L9.586 7H7a.997.997 0 0 0-1 1v2a1 1 0 0 1-2 0V8a3 3 0 0 1 3-3h2.586L8.293 3.707a.999.999 0 1 1 1.414-1.414M4 14a1 1 0 0 1 1-1c.394.001.785-.077 1.149-.229c.365-.151.696-.372.974-.652a1 1 0 0 1 1.001-.25a3 3 0 0 0 2.997-.748l3-3A3 3 0 0 0 15 6a1 1 0 0 1 1-1h1a3 3 0 0 1 3 3v10a3 3 0 0 1-3 3H7a3 3 0 0 1-3-3Z");
}

</style>
