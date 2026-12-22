<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="bb1yabc9f"/><path class="lw6t35brr"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:layout-board-split-duocolor-sharp" {...props}></Icon>
<style>
:global(.bb1yabc9f) {
  stroke-opacity: 0.4;
  d: path("M12 4v16m-8-8h8m0-3h8m-8 6h8");
}

:global(.lw6t35brr) {
  d: path("M4 4h16v16H4Z");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
