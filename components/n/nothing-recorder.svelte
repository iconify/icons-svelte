<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="jfe5f__hv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:nothing-recorder" {...props}></Icon>
<style>
:global(.jfe5f__hv) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M24 5.5v37m-4.625-24.667v12.333m-4.625-9.249v6.167M5.5 23.5v1m4.625-1v1m18.5-6.667v12.333m4.625-9.249v6.167M42.5 23.5v1m-4.625-1v1");
}

</style>
