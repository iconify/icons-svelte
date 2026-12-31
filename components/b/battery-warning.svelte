<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="racegdblq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:battery-warning" {...props}></Icon>
<style>
:global(.racegdblq) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M7 7H5a2 2 0 0 0-2 2v6a2 2 0 0 0 2 2h2m8-10h1a2 2 0 0 1 2 2v6a2 2 0 0 1-2 2h-1m6-7v4M11 7v6m0 4h.01");
}

</style>
