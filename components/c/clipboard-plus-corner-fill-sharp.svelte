<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="fr-w4g8nq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:clipboard-plus-corner-fill-sharp" {...props}></Icon>
<style>
:global(.fr-w4g8nq) {
  fill: currentColor;
  d: path("M9 2h6a1 1 0 0 1 1 1v1h3a1 1 0 0 1 1 1v6.122a1 1 0 0 1-1.25.968a3.01 3.01 0 0 0-3.678 2.233a1 1 0 0 1-.749.749a2.95 2.95 0 0 0-1.425.781a2.997 2.997 0 0 0 .114 4.4A1.002 1.002 0 0 1 12.347 22H5a1 1 0 0 1-1-1V5a1 1 0 0 1 1-1h3V3a1 1 0 0 1 1-1m5 4V4h-4v2Zm5 9v2h2a1 1 0 0 1 0 2h-2v2a1 1 0 0 1-2 0v-2h-2a1 1 0 0 1 0-2h2v-2a1 1 0 0 1 2 0");
}

</style>
