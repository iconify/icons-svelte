<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="xow6sdb9f"/><path class="dbr3jll6v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:opnsense" {...props}></Icon>
<style>
:global(.dbr3jll6v) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M35 35v7.5H15.5l-10-10V13H13v22z");
}

:global(.xow6sdb9f) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M13 13V5.5h19.5l10 10V35H35V13z");
}

</style>
