<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="q4i42_9ip"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:seesaw-sharp" {...props}></Icon>
<style>
:global(.q4i42_9ip) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M1.2873 11.3854L2 11.1716L22 5.1716L22.7117 4.9581M12 8.1716L18 19L6 19Z");
}

</style>
