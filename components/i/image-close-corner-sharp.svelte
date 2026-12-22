<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fybvef-kb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:image-close-corner-sharp" {...props}></Icon>
<style>
:global(.fybvef-kb) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 21H3V3h18v9M3 16l5-5l3.786 3.786M12 8a1 1 0 1 0 2 0a1 1 0 0 0-2 0m4 8l4 4m0-4l-4 4");
}

</style>
