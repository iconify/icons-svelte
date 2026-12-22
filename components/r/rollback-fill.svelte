<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="qbf2t6bbu"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:rollback-fill" {...props}></Icon>
<style>
:global(.qbf2t6bbu) {
  fill: currentColor;
  d: path("M6.707 5.707L5.414 7H9a2 2 0 0 1 2 2v4h4a2 2 0 0 1 2 2v4h4a1 1 0 0 1 0 2h-4a2 2 0 0 1-2-2v-4h-4a2 2 0 0 1-2-2V9H5.414l1.293 1.293a.999.999 0 1 1-1.414 1.414l-3-3a1 1 0 0 1 0-1.414l3-3a.999.999 0 1 1 1.414 1.414");
}

</style>
