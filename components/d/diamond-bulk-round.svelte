<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="bz2wx0ban"/><path class="mcpj9fzmu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:diamond-bulk-round" {...props}></Icon>
<style>
:global(.bz2wx0ban) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("m17.707 18.707l-2 2a5.243 5.243 0 0 1-7.414 0l-5-5a5.243 5.243 0 0 1 0-7.414l5-5a5.243 5.243 0 0 1 7.414 0l5 5a5.243 5.243 0 0 1 0 7.414Z");
}

:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.mcpj9fzmu) {
  d: path("M15.707 20.707a5.243 5.243 0 0 1-7.414 0l-5-5a5.243 5.243 0 0 1 0-7.414l5-5a5.243 5.243 0 0 1 7.414 0l5 5a5.243 5.243 0 0 1 0 7.414Zm3.586-6.414a3.243 3.243 0 0 0 0-4.586l-5-5a3.243 3.243 0 0 0-4.586 0l-5 5a3.243 3.243 0 0 0 0 4.586l5 5a3.243 3.243 0 0 0 4.586 0Z");
}

</style>
