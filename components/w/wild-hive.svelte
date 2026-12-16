<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="iuolb9j5d"/><path class="db0jnobln"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:wild-hive" {...props}></Icon>
<style>
:global(.db0jnobln) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M35.537 30.661V17.339L24 10.679l-11.537 6.66v13.322L24 37.321z");
}

:global(.iuolb9j5d) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M42.62 34.75v-21.5L24 2.5L5.38 13.25v21.5L24 45.5z");
}

</style>
