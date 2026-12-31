<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="s4ea95c4f"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:shorts-fill-sharp" {...props}></Icon>
<style>
:global(.s4ea95c4f) {
  fill: currentColor;
  d: path("M18 4a1 1 0 0 1 1 1v3H5V5a1 1 0 0 1 1-1Zm1.344 6l2.614 8.713A1 1 0 0 1 21 20h-7a1 1 0 0 1-.928-.629L12 16.693l-1.072 2.678A1 1 0 0 1 10 20H3a.997.997 0 0 1-.958-1.287L4.656 10Z");
}

</style>
