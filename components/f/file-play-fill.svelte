<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="xv1mfnbkw"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:file-play-fill" {...props}></Icon>
<style>
:global(.xv1mfnbkw) {
  fill: currentColor;
  d: path("M19.707 8.293A1 1 0 0 1 20 9v10a3 3 0 0 1-3 3H7a3 3 0 0 1-3-3V5a3 3 0 0 1 3-3h6c.265 0 .52.105.707.293ZM13 7a2 2 0 0 0 2 2h3l-5-5Zm-1.008 4.264A2 2 0 0 0 9 13v4a2.002 2.002 0 0 0 2.992 1.736l3.5-2a2 2 0 0 0 0-3.472Z");
}

</style>
