<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sezg26bsd"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:building-arch-round" {...props}></Icon>
<style>
:global(.sezg26bsd) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 21h18M4 21V9a4 4 0 0 1 4-4h8a4 4 0 0 1 4 4v12M8 21v-6a4 4 0 1 1 8 0v6");
}

</style>
