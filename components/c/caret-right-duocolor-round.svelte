<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e1y6m80ok"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:caret-right-duocolor-round" {...props}></Icon>
<style>
:global(.e1y6m80ok) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 12V9c0-.369.446-.554.707-.293l2.586 2.586a1 1 0 0 1 0 1.414l-2.586 2.586A.414.414 0 0 1 10 15z");
}

</style>
