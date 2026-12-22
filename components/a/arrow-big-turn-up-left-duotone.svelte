<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="vg349wb0a"/><path class="p189wlz5p"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:arrow-big-turn-up-left-duotone" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.p189wlz5p) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M21 21c-2-3-5-7-8-7h-1a1 1 0 0 0-1 1v3c0 .369-.631.369-1 0l-6-6a1.414 1.414 0 0 1 0-2l6-6c.369-.369 1-.369 1 0v3a1 1 0 0 0 1 1h1c5 0 7 5 8 13");
}

:global(.vg349wb0a) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M13 14h-1a1 1 0 0 0-1 1v3c0 .369-.631.369-1 0l-6-6a1.415 1.415 0 0 1 0-2l6-6c.369-.369 1-.369 1 0v3a1 1 0 0 0 1 1h1c5 0 7 5 8 13c-2-3-5-7-8-7");
}

</style>
