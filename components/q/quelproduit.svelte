<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="s4at_rbja"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:quelproduit" {...props}></Icon>
<style>
:global(.s4at_rbja) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M5.495 5.301h8.09v37h-8.09zm12.485 0h7.147v37H17.98zm11.542 0h4.666v37h-4.666zm11.786 0v37");
}

</style>
