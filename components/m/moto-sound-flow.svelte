<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<ellipse class="pzq7cfbxs"/><path class="dxi81hfuh"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:moto-sound-flow" {...props}></Icon>
<style>
:global(.dxi81hfuh) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M12.5 13.75c0-5.109 5.149-9.25 11.5-9.25s11.5 4.141 11.5 9.25v20.5c0 5.109-5.149 9.25-11.5 9.25s-11.5-4.141-11.5-9.25z");
}

:global(.pzq7cfbxs) {
  cx: 24px;
  cy: 11.25px;
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  rx: 10px;
  ry: 6.75px;
}

</style>
