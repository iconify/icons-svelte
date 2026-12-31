<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wkvyaqzwe"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:minus-large-bulk-round" {...props}></Icon>
<style>
:global(.wkvyaqzwe) {
  fill: currentColor;
  d: path("M3 11h18a1 1 0 0 1 0 2H3a1 1 0 0 1 0-2");
}

</style>
