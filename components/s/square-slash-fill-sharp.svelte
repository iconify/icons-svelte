<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="cfp2ei62r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:square-slash-fill-sharp" {...props}></Icon>
<style>
:global(.cfp2ei62r) {
  fill: currentColor;
  d: path("m4.414 3l-1-1H21a1 1 0 0 1 1 1v17.586Zm14.172 17l2 2H3a1 1 0 0 1-1-1V3.414Z");
}

</style>
