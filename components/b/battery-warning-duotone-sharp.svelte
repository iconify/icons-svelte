<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="lm7v5i1iw"/><path class="fbi-3hr9u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:battery-warning-duotone-sharp" {...props}></Icon>
<style>
:global(.fbi-3hr9u) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M7 7H3v10h4m8-10h3v10h-3m6-7v4M11 7v6m0 4h.01");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.lm7v5i1iw) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 7h15v10H3Z");
}

</style>
