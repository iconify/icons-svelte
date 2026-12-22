<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="gyocye-ef"/><path class="tdg1rbbsl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:filter-duotone" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.gyocye-ef) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M19 4a1 1 0 0 1 1 1v.586a1 1 0 0 1-.293.707l-5.414 5.414a1 1 0 0 0-.293.707v4.968a1 1 0 0 1-.553.894l-2.553 1.277A.62.62 0 0 1 10 19v-6.586a1 1 0 0 0-.293-.707L4.293 6.293A1 1 0 0 1 4 5.586V5a1 1 0 0 1 1-1Z");
}

:global(.tdg1rbbsl) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M12 4h7a1 1 0 0 1 1 1v.586a1 1 0 0 1-.293.707l-5.414 5.414a1 1 0 0 0-.293.707v4.968a1 1 0 0 1-.553.894l-2.553 1.277A.618.618 0 0 1 10 19v-6.586a1 1 0 0 0-.293-.707L4.293 6.293A1 1 0 0 1 4 5.586V5a1 1 0 0 1 1-1z");
}

</style>
