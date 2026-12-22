<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="du1yf95uq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:log-out-fill-sharp" {...props}></Icon>
<style>
:global(.du1yf95uq) {
  fill: currentColor;
  d: path("M2 3a1 1 0 0 1 1-1h11a1 1 0 0 1 1 1v6h-4a3 3 0 1 0 0 6h4v6a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1Zm16.586 10H11a1 1 0 0 1 0-2h7.586l-1.293-1.293a1 1 0 0 1 1.414-1.414l3 3a1 1 0 0 1 .009 1.405l-.001.001l-.001.001l-.005.005l-.001.001l-.001.001l-3 3a1 1 0 0 1-1.414-1.414Z");
}

</style>
