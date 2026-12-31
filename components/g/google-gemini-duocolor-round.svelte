<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="gm4zspifn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:google-gemini-duocolor-round" {...props}></Icon>
<style>
:global(.gm4zspifn) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 3c0 3.8 5.2 9 9 9c-3.8 0-9 5.2-9 9c0-3.8-5.2-9-9-9c3.8 0 9-5.2 9-9");
}

</style>
