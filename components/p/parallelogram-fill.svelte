<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="w1-i_3bdo"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:parallelogram-fill" {...props}></Icon>
<style>
:global(.w1-i_3bdo) {
  fill: currentColor;
  d: path("M18.15 20.434A2 2 0 0 1 16.198 22H4a1.8 1.8 0 0 1-1.759-2.193L5.85 3.566A2 2 0 0 1 7.802 2H20a1.8 1.8 0 0 1 1.759 2.193Z");
}

</style>
