<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="tuf25mble"/><path class="qob56srpd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:headlight-sharp-two-tone" {...props}></Icon>
<style>
:global(.gp_8x1bzb) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.qob56srpd) {
  d: path("M14 4C18.4183 4 22 7.5817 22 12C22 16.4183 18.4183 20 14 20L12 20L12 4ZM1 7L9 7M1 12L9 12M1 17L9 17");
}

:global(.tuf25mble) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M11 12L11 4C11 3.4477 11.4477 3 12 3L14 3C18.9706 3 23 7.0294 23 12C23 16.9706 18.9706 21 14 21L12 21C11.4477 21 11 20.5523 11 20Z");
  stroke: none;
}

</style>
