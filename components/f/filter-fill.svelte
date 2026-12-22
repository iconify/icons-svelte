<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o4vhsdbks"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:filter-fill" {...props}></Icon>
<style>
:global(.o4vhsdbks) {
  fill: currentColor;
  d: path("M19 3a2 2 0 0 1 2 2v.586A2 2 0 0 1 20.414 7L15 12.414v4.968a2 2 0 0 1-1.106 1.789l-2.552 1.276A1.618 1.618 0 0 1 9 19v-6.586L3.586 7A2 2 0 0 1 3 5.586V5a2 2 0 0 1 2-2Z");
}

</style>
