<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="hj7xtybmn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:calendar-warning-fill" {...props}></Icon>
<style>
:global(.hj7xtybmn) {
  fill: currentColor;
  d: path("M9 4h6V3a1 1 0 0 1 2 0v1h1a3 3 0 0 1 3 3v1H3V7a3 3 0 0 1 3-3h1V3a1 1 0 0 1 2 0Zm-6 6h18v9a3 3 0 0 1-3 3H6a3 3 0 0 1-3-3Zm10 6v-3a1 1 0 0 0-2 0v3a1 1 0 0 0 2 0m-.99 4a1 1 0 0 0 0-2H12a1 1 0 0 0 0 2Z");
}

</style>
