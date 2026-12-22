<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zav2ho7ug"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:square-number-0-fill" {...props}></Icon>
<style>
:global(.zav2ho7ug) {
  fill: currentColor;
  d: path("M2 5a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3v14a3 3 0 0 1-3 3H5a3 3 0 0 1-3-3Zm13 10V9a3 3 0 1 0-6 0v6a3 3 0 1 0 6 0m-2-6v6a1 1 0 0 1-2 0V9a1 1 0 0 1 2 0");
}

</style>
