<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="z5lb0gdkv"/><path class="vrn9obbdw"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:angle-fill" {...props}></Icon>
<style>
:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.vrn9obbdw) {
  d: path("M21 21L4.0013 21C3.2579 21 2.7744 20.2177 3.1069 19.5528L11.3832 3");
}

:global(.z5lb0gdkv) {
  fill: currentColor;
  d: path("M4.0013 21C3.2579 21 2.7744 20.2177 3.1069 19.5528L6.8554 12.056C10.2432 13.7499 12.3832 17.2123 12.3832 21Z");
  stroke: none;
}

</style>
