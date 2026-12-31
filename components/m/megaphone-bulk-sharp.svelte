<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="quwn4klnt"/><path class="a58umj94u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:megaphone-bulk-sharp" {...props}></Icon>
<style>
:global(.a58umj94u) {
  d: path("M12 14a1 1 0 0 1-1 1H5a1 1 0 0 1 0-2h5V8a1 1 0 0 1 2 0Z");
}

:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.quwn4klnt) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M3 15a1 1 0 0 1-1-1V8a1 1 0 0 1 1-1h7.764l9.789-4.894A1 1 0 0 1 22 3v16a1 1 0 0 1-1.447.894L10.764 15H10v6a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1v-6Z");
}

</style>
