<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yug57r9az"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:filter-check-sharp" {...props}></Icon>
<style>
:global(.yug57r9az) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M2 3L20 3L13 11.5001L13 19L9 21L9 11.5001L2 3ZM16.7071 15.7071L17 16L18.6667 17.6667L22 14.3333L22.2929 14.0404");
}

</style>
