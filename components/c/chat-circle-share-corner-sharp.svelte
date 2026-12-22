<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="ff5mixbdq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:chat-circle-share-corner-sharp" {...props}></Icon>
<style>
:global(.ff5mixbdq) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M11 20.887A8.9 8.9 0 0 1 8 20l-5 1l1-5a8.944 8.944 0 1 1 16.873-5.125M17 15h4v4m0-4l-6 6");
}

</style>
