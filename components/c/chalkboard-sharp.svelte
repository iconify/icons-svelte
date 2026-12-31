<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f2l20wbvk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:chalkboard-sharp" {...props}></Icon>
<style>
:global(.f2l20wbvk) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 17H3V3h18v7M7 12c1-3 2-4 3-4c2 0 0 4 2 4c1 0 1-1 2-2m0 9l5-5l2 2l-5 5Z");
}

</style>
