<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="gtl44jsay"/><path class="koj7qgtej"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:shoe-duotone-sharp" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.gtl44jsay) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 18V7c2.336 2.334 4.298 1.55 6-1l6 5c3.5.5 6 1.5 6 4v3Z");
}

:global(.koj7qgtej) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 14V7c2 2 4 2 6-1l6 5c3.5.5 6 1.5 6 4M11 8l-2 2m5 1l-2 2m9 2v3H3v-4");
}

</style>
