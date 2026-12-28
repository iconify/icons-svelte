<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="maebw998d"/><path class="ss1knxb-b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:crosswalk-sharp-two-tone" {...props}></Icon>
<style>
:global(.gp_8x1bzb) {
  fill: none;
  stroke: currentColor;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.maebw998d) {
  stroke-opacity: 0.4;
  d: path("M1.9818 22.8101L6.1622 1.1899M22.0182 22.8101L17.8378 1.1899");
}

:global(.ss1knxb-b) {
  d: path("M7.18 20.9L8.06 12.1M12 21L12 12M16.82 20.9L15.94 12.1M12 1L12 8");
}

</style>
