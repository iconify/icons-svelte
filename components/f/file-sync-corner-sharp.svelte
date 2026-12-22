<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wft90_bcw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:file-sync-corner-sharp" {...props}></Icon>
<style>
:global(.wft90_bcw) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M13 3H5v18h6m2-18l6 6m-6-6v6h6m2 11a3.605 3.605 0 0 1-6 0m2 0h-2v2m0-6a3.605 3.605 0 0 1 6 0m-2 0h2v-2");
}

</style>
