<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="njiiqpmtg"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fluent:divider-horizontal-text-24-filled" {...props}></Icon>
<style>
:global(.njiiqpmtg) {
  fill: currentColor;
  d: path("M16.5 19a1 1 0 1 1 0 2h-9a1 1 0 1 1 0-2zm0-4a1 1 0 1 1 0 2h-9a1 1 0 1 1 0-2zm3.5-4a1 1 0 1 1 0 2H4a1 1 0 1 1 0-2zm-3.5-4a1 1 0 1 1 0 2h-9a1 1 0 0 1 0-2zm0-4a1 1 0 1 1 0 2h-9a1 1 0 0 1 0-2z");
}

</style>
