<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="c1vgusbgu"/><path class="igutvybbi"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:mobile-chat-corner-top-right-duocolor-sharp" {...props}></Icon>
<style>
:global(.c1vgusbgu) {
  stroke-opacity: 0.4;
  d: path("M17 8h-1l-3 3V3h8v5z");
}

:global(.igutvybbi) {
  d: path("M9 3H3v18h10v-6");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
