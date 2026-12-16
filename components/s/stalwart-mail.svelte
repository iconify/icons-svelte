<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="zhehulbas"/><path class="wioald5or"/><path class="k5opgac-k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:stalwart-mail" {...props}></Icon>
<style>
:global(.k5opgac-k) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M42.5 26L24 36L5.5 26m37 7.921L33.1 39m-18.2 0l-9.4-5.079");
}

:global(.wioald5or) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M42.5 19L24 29L5.5 19L24 9z");
}

:global(.zhehulbas) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M24 9v10h18.5");
}

</style>
