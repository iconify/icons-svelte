<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="e9xahwfxn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:car-door-sharp" {...props}></Icon>
<style>
:global(.e9xahwfxn) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M2 21L2 11L3.8 3L11.4 3L22 11.6L22 21L2 21ZM2 11L21.26 11M5 15L10 15");
}

</style>
