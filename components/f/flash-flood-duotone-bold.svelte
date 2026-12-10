<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="s0phu2bbs"><path class="ykyezg7uj"/><path class="d_2hqvb3w"/><path class="ya0dtrnfj"/><path class="cqw1yd37m"/><path class="hsdocabsb"/><path class="p759u9b6l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:flash-flood-duotone-bold" {...props}></Icon>
<style>
:global(.cqw1yd37m) {
  d: path("M13.5 2 11 4.5h2.5L11 7");
}

:global(.d_2hqvb3w) {
  stroke-width: var(--svg-stroke-width--5-5px, 5.5px);
  d: path("m3 13 2.5 -2.5L8 13l2.5 -2.5L13 13l2.5 -2.5L18 13l2.5 -2.5");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.hsdocabsb) {
  d: path("m3 13 2.5 -2.5L8 13l2.5 -2.5L13 13l2.5 -2.5L18 13l2.5 -2.5");
}

:global(.p759u9b6l) {
  d: path("m3 18 2.5 -2.5L8 18l2.5 -2.5L13 18l2.5 -2.5L18 18l2.5 -2.5");
}

:global(.s0phu2bbs) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2-5px, 2.5px);
}

:global(.ya0dtrnfj) {
  stroke-width: var(--svg-stroke-width--5-5px, 5.5px);
  d: path("m3 18 2.5 -2.5L8 18l2.5 -2.5L13 18l2.5 -2.5L18 18l2.5 -2.5");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.ykyezg7uj) {
  stroke-width: var(--svg-stroke-width--5-5px, 5.5px);
  d: path("M13.5 2 11 4.5h2.5L11 7");
  opacity: var(--svg-opacity--0-2, 0.2);
}

</style>
