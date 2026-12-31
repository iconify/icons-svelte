<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="pkbl_6tlo"/><path class="mdclv_qnh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:calendar-download-corner-duocolor-sharp" {...props}></Icon>
<style>
:global(.mdclv_qnh) {
  d: path("M11.535 21H4V5h16v6.127M4 9h16M8 3v2m8-2v2");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.pkbl_6tlo) {
  stroke-opacity: 0.4;
  d: path("m15 18l3 3l3-3m-3 3v-6");
}

</style>
