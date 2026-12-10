<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="d1fll1rbt"/><path class="xtksy7noc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:context-menu-sharp-two-tone" {...props}></Icon>
<style>
:global(.d1fll1rbt) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M5.7765 11.1775L3 3L11.1708 5.9127L7.7156 7.5859L5.7765 11.1775Z");
  stroke: none;
}

:global(.gp_8x1bzb) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.xtksy7noc) {
  d: path("M14.17 7L21 7L21 21L7 21L7 14.17M10 12L18 12M10 16L18 16M5.7765 11.1775L3 3L11.1708 5.9127L7.7156 7.5859L5.7765 11.1775Z");
}

</style>
