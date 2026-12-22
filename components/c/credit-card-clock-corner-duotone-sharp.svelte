<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="v9swvfzft"/><path class="atluyhbgy"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:credit-card-clock-corner-duotone-sharp" {...props}></Icon>
<style>
:global(.atluyhbgy) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M10 19H3V5h18v4.015M3 9h18M7 15h3.25M14 18a4 4 0 1 0 8 0a4 4 0 0 0-8 0m4-1v1h1");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.v9swvfzft) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m21 9.015l-1 .005l-3.769 1.171A8.006 8.006 0 0 0 10.056 19H3V5h18Z");
}

</style>
