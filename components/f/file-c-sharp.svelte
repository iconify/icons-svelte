<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="goon0suib"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:file-c-sharp" {...props}></Icon>
<style>
:global(.goon0suib) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M5 11V3h8m6 6v2m-6-8l6 6m-6-6v6h6m-5 6h-2c-1.1 0-2 .9-2 2v2c0 1.1.9 2 2 2h2");
}

</style>
