<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="vh7tgfzyy"/><path class="ivn_9j3zi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:background-blur-duotone" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.ivn_9j3zi) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 5a2 2 0 0 1 2-2h14a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2Zm3 5h.01M6 14h.01M10 6h.01m-.51 4a.5.5 0 1 0 1 0a.5.5 0 0 0-1 0m.5 0h.01m-.51 4a.5.5 0 1 0 1 0a.5.5 0 0 0-1 0m.5 0h.01M10 18h.01M14 6h.01m-.51 4a.5.5 0 1 0 1 0a.5.5 0 0 0-1 0m.5 0h.01m-.51 4a.5.5 0 1 0 1 0a.5.5 0 0 0-1 0m.5 0h.01M14 18h.01M18 10h.01M18 14h.01");
}

:global(.vh7tgfzyy) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M5 3h14a2 2 0 0 1 2 2v14a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2");
}

</style>
