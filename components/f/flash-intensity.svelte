<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="uuue1ib_j"/><path class="gyt0yxb6i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:flash-intensity" {...props}></Icon>
<style>
:global(.gyt0yxb6i) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M22.378 28.51h3.244v5.402h-3.244zM24 12.882V5.5m-6.228 7.382l-3.061-4.321m15.517 4.321l3.061-4.321");
}

:global(.uuue1ib_j) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M32.853 17.12H15.147a1.236 1.236 0 0 0-1.07 1.855l5.132 8.89v12.51c0 1.174.951 2.125 2.125 2.125h5.332a2.124 2.124 0 0 0 2.125-2.125v-12.51l5.132-8.89a1.236 1.236 0 0 0-1.07-1.854");
}

</style>
