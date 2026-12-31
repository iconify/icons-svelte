<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="sil7udblu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:package-fill-sharp" {...props}></Icon>
<style>
:global(.sil7udblu) {
  fill: currentColor;
  d: path("m3.382 7l1.724-3.447A1 1 0 0 1 6 3h12c.379 0 .725.214.894.553L20.618 7ZM21 9v11a1 1 0 0 1-1 1H4a1 1 0 0 1-1-1V9Z");
}

</style>
