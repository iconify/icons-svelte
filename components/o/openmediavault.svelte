<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="g2wj9jbhp"/><path class="k7_y4ecnh"/><path class="z2s--udgg"/><path class="ly35cj7ss"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:openmediavault" {...props}></Icon>
<style>
:global(.g2wj9jbhp) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M9.5 5.5h29c2.216 0 4 1.784 4 4v29c0 2.216-1.784 4-4 4h-29c-2.216 0-4-1.784-4-4v-29c0-2.216 1.784-4 4-4");
}

:global(.k7_y4ecnh) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M11.5 9.5h25c1.108 0 2 .892 2 2v25c0 1.108-.892 2-2 2h-25c-1.108 0-2-.892-2-2v-25c0-1.108.892-2 2-2");
}

:global(.ly35cj7ss) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M17.5 15a1.5 1.5 0 1 1-3 0a1.5 1.5 0 0 1 3 0m0 9a1.5 1.5 0 1 1-1.5-1.5a1.5 1.5 0 0 1 1.5 1.5m0 9a1.5 1.5 0 0 1-3 0a1.5 1.5 0 0 1 3 0");
}

:global(.z2s--udgg) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M12.5 11.5h23c.554 0 1 .446 1 1v5c0 .554-.446 1-1 1h-23c-.554 0-1-.446-1-1v-5c0-.554.446-1 1-1m0 9h23c.554 0 1 .446 1 1v5c0 .554-.446 1-1 1h-23c-.554 0-1-.446-1-1v-5c0-.554.446-1 1-1m0 9h23c.554 0 1 .446 1 1v5c0 .554-.446 1-1 1h-23c-.554 0-1-.446-1-1v-5c0-.554.446-1 1-1");
}

</style>
