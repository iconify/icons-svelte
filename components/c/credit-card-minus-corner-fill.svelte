<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m1t2buhuk"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:credit-card-minus-corner-fill" {...props}></Icon>
<style>
:global(.m1t2buhuk) {
  fill: currentColor;
  d: path("M22 7v1H2V7a3 3 0 0 1 3-3h14a3 3 0 0 1 3 3M2 10h20v3a1 1 0 0 1-1 1h-6a2.996 2.996 0 0 0-3.005 2.999a2.96 2.96 0 0 0 .401 1.502A1 1 0 0 1 11.529 20H5a3 3 0 0 1-3-3Zm5 4a1 1 0 0 0 0 2h2a1 1 0 0 0 0-2Zm8 2h6a1 1 0 0 1 0 2h-6a1 1 0 0 1 0-2");
}

</style>
