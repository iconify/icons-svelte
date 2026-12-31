<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="oofm5gbdx"/><path class="i-g3zkbbz"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:dress-duocolor-round" {...props}></Icon>
<style>
:global(.i-g3zkbbz) {
  d: path("m8 3l-.865 4.327a2 2 0 0 0 .172 1.287L9 12l-3.057 5.503C5.07 19.073 6.205 21 8 21h8c1.795 0 2.929-1.928 2.057-3.497L15 12l1.693-3.386a2 2 0 0 0 .172-1.287L16 3m-7 9h6");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.oofm5gbdx) {
  stroke-opacity: 0.4;
  d: path("M16 3a4 4 0 1 1-8 0");
}

</style>
