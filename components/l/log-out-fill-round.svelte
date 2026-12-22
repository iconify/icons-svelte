<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i6nrcd43v"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:log-out-fill-round" {...props}></Icon>
<style>
:global(.i6nrcd43v) {
  fill: currentColor;
  d: path("M7 2h3a5 5 0 0 1 5 5v2h-4a3 3 0 1 0 0 6h4v2a5 5 0 0 1-5 5H7a5 5 0 0 1-5-5V7a5 5 0 0 1 5-5m11.586 11H11a1 1 0 0 1 0-2h7.586l-1.293-1.293a1 1 0 0 1 1.414-1.414l3 3a1 1 0 0 1 .009 1.405l-.001.001l-.001.001l-.005.005l-.001.001l-.001.001l-3 3a1 1 0 0 1-1.414-1.414Z");
}

</style>
