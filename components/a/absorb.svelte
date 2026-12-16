<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="lm7ukk9yz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:absorb" {...props}></Icon>
<style>
:global(.lm7ukk9yz) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M24.005 3.5v41m4.019-38.147v35.294m4.02-30.882v26.47m4.02-21.078v15.686m4.019-12.745v9.804M19.976 6.353v35.294m-4.02-30.882v26.47m-4.02-21.078v15.686M7.917 19.098v9.804");
}

</style>
