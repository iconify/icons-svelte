<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xs4lt_bqt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:image-upload-corner-sharp" {...props}></Icon>
<style>
:global(.xs4lt_bqt) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11.535 21H3V3h18v8.535M3 16l5-5l4.172 4.172M12 8a1 1 0 1 0 2 0a1 1 0 0 0-2 0m9 10l-3-3l-3 3m3-3v6");
}

</style>
