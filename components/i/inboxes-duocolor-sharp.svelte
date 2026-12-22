<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="uicuicb5z"/><path class="qmum7ub0l"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:inboxes-duocolor-sharp" {...props}></Icon>
<style>
:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.qmum7ub0l) {
  d: path("m3 9l2-6h14l2 6v12H3z");
}

:global(.uicuicb5z) {
  stroke-opacity: 0.4;
  d: path("M3 9h5l2 2h4l2-2h5M3 15h5l2 2h4l2-2h5");
}

</style>
