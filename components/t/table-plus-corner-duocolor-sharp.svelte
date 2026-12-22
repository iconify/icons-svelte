<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="h7-t2qbtf"/><path class="uc-srvb4q"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:table-plus-corner-duocolor-sharp" {...props}></Icon>
<style>
:global(.h7-t2qbtf) {
  stroke-opacity: 0.4;
  d: path("M15 18h6m-3-3v6");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.uc-srvb4q) {
  d: path("M11.127 20H4V4h16v7.127M4 9h16M4 15h7.535M12 4v5");
}

</style>
