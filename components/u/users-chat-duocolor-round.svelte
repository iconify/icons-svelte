<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="ne5lv6bfn"/><path class="uw0zc8baf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:users-chat-duocolor-round" {...props}></Icon>
<style>
:global(.ne5lv6bfn) {
  stroke-opacity: 0.4;
  d: path("M12 7h-2a2 2 0 1 1 0-4h4a2 2 0 1 1 0 4l-2 3z");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.uw0zc8baf) {
  d: path("M4 12a2 2 0 1 0 4 0a2 2 0 0 0-4 0m-1 9a3 3 0 0 1 6 0m7-9a2 2 0 1 0 4 0a2 2 0 0 0-4 0m-1 9a3 3 0 0 1 6 0");
}

</style>
