<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="dovl0u3mx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:plane-side-duocolor-round" {...props}></Icon>
<style>
:global(.dovl0u3mx) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M8 10h11a2 2 0 1 1 0 4h-4l-4.707 4.707a1 1 0 0 1-.707.293H9a.677.677 0 0 1-.629-.928L10 14H5.802a1 1 0 0 1-.976-.783l-1.61-7.24A.802.802 0 0 1 4 5h.434a1 1 0 0 1 .857.486z");
}

</style>
