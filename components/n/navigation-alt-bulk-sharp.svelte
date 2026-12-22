<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="pnee0rhwl"/><path class="l1w25abni"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:navigation-alt-bulk-sharp" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.l1w25abni) {
  d: path("M18.949 20.684a.999.999 0 0 1-1.396 1.21L12 19.118l-5.553 2.776a.999.999 0 0 1-1.396-1.21l6-18a1 1 0 0 1 1.898 0ZM12 6.162L7.712 19.026l3.841-1.92a1 1 0 0 1 .894 0l3.841 1.92Z");
}

:global(.pnee0rhwl) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m15.949 11.684l3 9a.999.999 0 0 1-1.396 1.21L12 19.118l-5.553 2.776a.999.999 0 0 1-1.396-1.21l6-18a1 1 0 0 1 1.898 0Z");
}

</style>
