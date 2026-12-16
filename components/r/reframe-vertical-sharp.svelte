<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="p7ovprb7b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:reframe-vertical-sharp" {...props}></Icon>
<style>
:global(.p7ovprb7b) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 8L3 16L21 16L21 8L3 8ZM6 5L6 2L8.5 2M10.5 2L13.5 2M15.5 2L18 2L18 5M6 19L6 22L8.5 22M10.5 22L13.5 22M15.5 22L18 22L18 19");
}

</style>
