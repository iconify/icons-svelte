<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="cq9k3ib9s"/><path class="a4huq2bqu"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:chart-line-multi-duocolor" {...props}></Icon>
<style>
:global(.a4huq2bqu) {
  d: path("m7 10l2.773-2.773a2 2 0 0 1 2.615-.186l1.224.918a2 2 0 0 0 2.615-.186L21 3M3 4v14a2 2 0 0 0 2 2h16");
}

:global(.cq9k3ib9s) {
  stroke-opacity: 0.4;
  d: path("m7 16l3.011-2.258a2 2 0 0 1 2.095-.19l1.724.863a2 2 0 0 0 2.175-.252L21 10");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
