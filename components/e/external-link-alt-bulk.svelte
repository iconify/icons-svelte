<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="qa0pt27cq"/><path class="lgl2z8jqz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:external-link-alt-bulk" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.lgl2z8jqz) {
  d: path("M17 18a1 1 0 0 0 1-1V7a1 1 0 0 0-1-1H7a.997.997 0 0 0-1 1v3a1 1 0 0 1-2 0V7a3 3 0 0 1 3-3h10a3 3 0 0 1 3 3v10a3 3 0 0 1-3 3h-3a1 1 0 0 1 0-2Zm-7-3v5a1 1 0 0 1-2 0v-2.586l-4.293 4.293a.999.999 0 1 1-1.414-1.414L6.586 16H4a1 1 0 0 1 0-2h5a1 1 0 0 1 1 1");
}

:global(.qa0pt27cq) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M14 20a1 1 0 0 1-.707-.293l-9-9A1 1 0 0 1 4 10V7a3 3 0 0 1 3-3h10a3 3 0 0 1 3 3v10a3 3 0 0 1-3 3Z");
}

</style>
