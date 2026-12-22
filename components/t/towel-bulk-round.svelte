<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="c_34mnb7l"/><path class="gdn3evbij"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:towel-bulk-round" {...props}></Icon>
<style>
:global(.c_34mnb7l) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M6 5a1 1 0 0 1 1-1h10a1 1 0 0 1 1 1v11a5 5 0 0 1-5 5h-2a5 5 0 0 1-5-5Z");
}

:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.gdn3evbij) {
  d: path("M4 7a1 1 0 0 1-2 0V3a1 1 0 0 1 2 0v1h16V3a1 1 0 0 1 2 0v4a1 1 0 0 1-2 0V6H4Zm3 4h10a1 1 0 0 1 0 2H7a1 1 0 0 1 0-2m0 4h10a1 1 0 0 1 0 2H7a1 1 0 0 1 0-2");
}

</style>
