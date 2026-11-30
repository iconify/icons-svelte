<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><circle class="hllyxzboc"/><path class="h1tv0mbph"/><path class="c5cjgzbpf"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="solar:magnifier-x-linear" {...props}></Icon>
<style>
:global(.c5cjgzbpf) {
  d: path("M18.2168 18.2178L21.9994 22.0004");
}

:global(.h1tv0mbph) {
  d: path("M9.73223 9.73206L11.5 11.4998M11.5 11.4998L13.2678 13.2676M11.5 11.4998L9.73223 13.2676M11.5 11.4998L13.2678 9.73206");
}

:global(.hllyxzboc) {
  cx: 11.5px;
  cy: 11.5px;
  r: 9.5px;
}

:global(.ipq1z-bjh) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

</style>
