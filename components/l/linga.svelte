<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="p3hczs86i"/><path class="p2fmseb7f"/><circle class="doghthkdt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:linga" {...props}></Icon>
<style>
:global(.doghthkdt) {
  cx: 18.44px;
  cy: 8.495px;
  r: 3.995px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.p2fmseb7f) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m12.547 17.683l9.41-1.792V43.5");
}

:global(.p3hczs86i) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M15.169 17.184V43.5m-2.971 0h22.87l.734-7.292c-1.148 4.644-5.028 7.292-8.024 7.292");
}

</style>
