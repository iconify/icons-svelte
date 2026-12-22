<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="au5zr6b4y"/><path class="wa833t9kh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:square-dashed-square-top-right-arrow-up-right-duocolor-sharp" {...props}></Icon>
<style>
:global(.au5zr6b4y) {
  stroke-opacity: 0.4;
  d: path("M12 3h9v9h-9ZM5 15h4v4m0-4l-6 6");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.wa833t9kh) {
  d: path("M3 6V3h3m15 15v3h-3");
}

</style>
