<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="ygucfu7zs"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:real" {...props}></Icon>
<style>
:global(.ygucfu7zs) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m13.965 10.442l-1.876-3.21H5.5l19.598 33.536l3.147-5.89L16.483 14.75h17.842l-3.418 5.127h5.303l3.418-5.127l2.872-4.308z");
}

</style>
