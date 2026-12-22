<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qtm2embns"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:trapezoid-fill" {...props}></Icon>
<style>
:global(.qtm2embns) {
  fill: currentColor;
  d: path("M20.434 5.85A2 2 0 0 1 22 7.802v8.396a2 2 0 0 1-1.566 1.952L4.193 21.759A1.8 1.8 0 0 1 2 20V4a1.8 1.8 0 0 1 2.193-1.759Z");
}

</style>
