<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="ieww7dboy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:freeipa" {...props}></Icon>
<style>
:global(.ieww7dboy) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M8.181 19.07L20.043 7.206a2.07 2.07 0 0 1 2.934 0l6.5 6.5m-6.5 24.307a2.07 2.07 0 0 1-2.934 0L6.107 24.078a2.07 2.07 0 0 1 0-2.934m21.271 5.134l-2.2-2.2a2.07 2.07 0 0 1 0-2.934l4.4-4.401a2.07 2.07 0 0 1 2.935 0l4.4 4.4a2.07 2.07 0 0 1 0 2.935m-9.535 2.2l15.124 15.124m-5.589-17.324l-5.868 5.868m-2.008 2.008l-6.06 6.06");
}

</style>
