<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="s16ypvbkx"/><path class="nqfi1fhxd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:tie-duocolor" {...props}></Icon>
<style>
:global(.nqfi1fhxd) {
  d: path("m14 7l2.805 8.414a1 1 0 0 1-.242 1.023l-3.856 3.856a1 1 0 0 1-1.414 0l-3.856-3.856a1 1 0 0 1-.242-1.023L10 7");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.s16ypvbkx) {
  stroke-opacity: 0.4;
  d: path("M10 7L8.447 3.894A.618.618 0 0 1 9 3h6c.46 0 .758.483.553.894L14 7Z");
}

</style>
