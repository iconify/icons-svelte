<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="n2q8ljmjt"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:puffco" {...props}></Icon>
<style>
:global(.n2q8ljmjt) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m22.318 40.685l-9.084-5V18.64l9.084-6zm3.028-34.152l9.084 5v17.046l-9.084 6z");
}

</style>
