<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="zjq99wbht"/><path class="d1zfw9cuc"/><path class="wvw5gccnj"/><path class="iem1pyb4w"/><path class="v_33wotju"/><path class="me6k632rv"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:wind-chill-duotone-regular" {...props}></Icon>
<style>
:global(.d1zfw9cuc) {
  stroke-width: var(--svg-stroke-width--5px, 5px);
  d: path("M3 14h12a3 3 0 1 1 -3 3");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.iem1pyb4w) {
  d: path("M16 2v8m-4 0 8 -8");
}

:global(.me6k632rv) {
  d: path("M4 20h10");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.v_33wotju) {
  d: path("M3 14h12a3 3 0 1 1 -3 3");
}

:global(.wvw5gccnj) {
  stroke-width: var(--svg-stroke-width--5px, 5px);
  d: path("M4 20h10");
  opacity: var(--svg-opacity--0-2, 0.2);
}

:global(.zjq99wbht) {
  stroke-width: var(--svg-stroke-width--5px, 5px);
  d: path("M16 2v8m-4 0 8 -8");
  opacity: var(--svg-opacity--0-2, 0.2);
}

</style>
