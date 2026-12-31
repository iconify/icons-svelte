<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="osjxn9b1k"/><path class="fj4xr-n_w"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:pants-duotone-sharp" {...props}></Icon>
<style>
:global(.fj4xr-n_w) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("m18 7l2 14h-6l-2-9l-2 9H4L6 7m0 0V3h12v4M6 7h12");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.osjxn9b1k) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M6 3h12v4l2 14h-6l-2-9l-2 9H4L6 7Z");
}

</style>
