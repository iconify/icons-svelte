<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="kr82f_mcm"/><path class="qe07hwbjc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:slate" {...props}></Icon>
<style>
:global(.kr82f_mcm) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m5.5 28.407l8.796-8.814V6.206L5.5 15.02zm28.204 13.387L42.5 32.98V19.593l-8.796 8.814z");
}

:global(.qe07hwbjc) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m5.5 28.407l8.796-8.814H42.5l-8.796 8.814zm27.623-12.944H14.296V6.206H42.5zM14.877 32.536h18.827v9.258H5.5z");
}

</style>
