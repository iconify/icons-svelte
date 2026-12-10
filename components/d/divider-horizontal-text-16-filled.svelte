<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":16,"height":16};
const content = `<path class="hm86ojs_z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fluent:divider-horizontal-text-16-filled" {...props}></Icon>
<style>
:global(.hm86ojs_z) {
  fill: currentColor;
  d: path("M11.25 13a.75.75 0 0 1 0 1.5h-6.5a.75.75 0 0 1 0-1.5zm0-3a.75.75 0 0 1 0 1.5h-6.5a.75.75 0 0 1 0-1.5zm2-3a.75.75 0 0 1 0 1.5H2.75a.75.75 0 0 1 0-1.5zm-2-3a.75.75 0 0 1 0 1.5h-6.5a.75.75 0 0 1 0-1.5zm0-3a.75.75 0 0 1 0 1.5h-6.5a.75.75 0 0 1 0-1.5z");
}

</style>
