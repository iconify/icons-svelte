<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="n4hqyu_ho"/><path class="jo_5u8bpt"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:high-heel-duotone-sharp" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.jo_5u8bpt) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 4c3 5 7 8.5 12 10c3 .8 6 1 6 3v3h-7c-2.5-2.5-5-7-11-7Zm0 9v7");
}

:global(.n4hqyu_ho) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M3 4c2.795 4.656 6.711 8.411 12 10c3 .8 6 1 6 3v3h-7c-2.5-2.5-5-7-11-7Z");
}

</style>
