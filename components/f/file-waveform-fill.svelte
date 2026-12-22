<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m-yvixb0a"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:file-waveform-fill" {...props}></Icon>
<style>
:global(.m-yvixb0a) {
  fill: currentColor;
  d: path("M19.707 8.293A1 1 0 0 1 20 9v10a3 3 0 0 1-3 3H7a3 3 0 0 1-3-3V5a3 3 0 0 1 3-3h6c.265 0 .52.105.707.293ZM13 7a2 2 0 0 0 2 2h3l-5-5Zm0 5a1 1 0 0 0-2 0v6a1 1 0 0 0 2 0Zm-4 4v-2a1 1 0 0 0-2 0v2a1 1 0 0 0 2 0m8 0v-2a1 1 0 0 0-2 0v2a1 1 0 0 0 2 0");
}

</style>
