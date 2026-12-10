<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="d_rx4pb0x"/><path class="ohpem_bsj"/><path class="m28zkyqfc"/><path class="m3frinioa"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:gloves-outline-regular" {...props}></Icon>
<style>
:global(.d_rx4pb0x) {
  d: path("M6 18V7a3 3 0 0 1 6 0v11Z");
}

:global(.m28zkyqfc) {
  d: path("M6 14h6");
}

:global(.m3frinioa) {
  d: path("M15 15h5");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.ohpem_bsj) {
  d: path("M15 18v-8a2.5 2.5 0 0 1 5 0v8Z");
}

</style>
