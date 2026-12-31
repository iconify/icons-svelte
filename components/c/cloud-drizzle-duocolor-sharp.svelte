<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="nbz0tmgkz"/><path class="b1egz1dwh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:cloud-drizzle-duocolor-sharp" {...props}></Icon>
<style>
:global(.b1egz1dwh) {
  d: path("M7 15a4 4 0 1 1 0-8c2-6 11-5 11 2a3 3 0 0 1 0 6Z");
}

:global(.nbz0tmgkz) {
  stroke-opacity: 0.4;
  d: path("m8.25 18l-.5 1m4.5 1l-.5 1m4.5-3l-.5 1");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
