<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w92thlbdn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:credit-card-off" {...props}></Icon>
<style>
:global(.w92thlbdn) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M19.823 18.823c-.25.114-.53.177-.823.177H5a2 2 0 0 1-2-2V7a2 2 0 0 1 2-2h1m6 0h7a2 2 0 0 1 2 2v7M3 9h7m6 0h5M7 15h4M3 2l19 19");
}

</style>
