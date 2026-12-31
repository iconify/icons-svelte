<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="t20xp2mhg"/><path class="b_qjc8b3b"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:pentagon-info-duocolor" {...props}></Icon>
<style>
:global(.b_qjc8b3b) {
  d: path("M12 21H7.528a2 2 0 0 1-1.93-1.474l-2.247-8.24a2 2 0 0 1 .701-2.105l6.72-5.226a2 2 0 0 1 2.456 0l6.72 5.226a2 2 0 0 1 .701 2.105l-2.247 8.24A2 2 0 0 1 16.472 21z");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.t20xp2mhg) {
  stroke-opacity: 0.4;
  d: path("M12 9h.01M12 12v4");
}

</style>
