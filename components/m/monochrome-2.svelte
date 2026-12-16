<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="i6re5vjea"/><path class="vyv8448hq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:monochrome-2" {...props}></Icon>
<style>
:global(.i6re5vjea) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M17.525 5.383v12.333h12.333V30.05h12.334V5.383z");
}

:global(.vyv8448hq) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M29.858 42.383V30.05H17.525V17.716H5.191v24.667z");
}

</style>
