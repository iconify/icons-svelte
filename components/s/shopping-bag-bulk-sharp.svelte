<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="n_3j-t1ab"/><path class="k_v93ubdp"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:shopping-bag-bulk-sharp" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.k_v93ubdp) {
  d: path("M7.393 5.053A5 5 0 0 1 17 7a1 1 0 0 1-2 0a2.998 2.998 0 0 0-4.962-2.269A3 3 0 0 0 9 7a1 1 0 0 1-2 0c0-.67.132-1.329.393-1.947");
}

:global(.n_3j-t1ab) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M5 6h14a1 1 0 0 1 1 1v14a1 1 0 0 1-1 1H5a1 1 0 0 1-1-1V7a1 1 0 0 1 1-1");
}

</style>
