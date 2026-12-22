<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="f79djqbzt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:file-txt" {...props}></Icon>
<style>
:global(.f79djqbzt) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M5 11V5a2 2 0 0 1 2-2h6m6 6v2m-6-8l6 6m-6-6v4a2 2 0 0 0 2 2h4M3 15h4m-2 0v6m5-6l4 6m0-6l-4 6m7-6h4m-2 0v6");
}

</style>
