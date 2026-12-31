<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hbn6nsbjv"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:pentagon-minus-fill-sharp" {...props}></Icon>
<style>
:global(.hbn6nsbjv) {
  fill: currentColor;
  d: path("m12.614 2.211l9 7a1 1 0 0 1 .351 1.052l-3 11A1 1 0 0 1 18 22H6a1 1 0 0 1-.965-.737l-3-11a1 1 0 0 1 .351-1.052l9-7a1 1 0 0 1 1.228 0M9 12a1 1 0 0 0 0 2h6a1 1 0 0 0 0-2Z");
}

</style>
