<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="z-o-acctb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:window-edit-fill-sharp" {...props}></Icon>
<style>
:global(.z-o-acctb) {
  fill: currentColor;
  d: path("M22 7H2V4a1 1 0 0 1 1-1h18a1 1 0 0 1 1 1Zm0 2v11a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1V9Zm-10.293 9.707l4-4a1 1 0 0 0 0-1.414l-2-2a1 1 0 0 0-1.414 0l-4 4A1 1 0 0 0 8 16v2a1 1 0 0 0 1 1h2c.265 0 .52-.105.707-.293");
}

</style>
