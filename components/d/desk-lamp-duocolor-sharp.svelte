<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="j-vdbeuwc"/><path class="k790oyb6n"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:desk-lamp-duocolor-sharp" {...props}></Icon>
<style>
:global(.j-vdbeuwc) {
  stroke-opacity: 0.4;
  d: path("m8 21l-3-8l5-6M4 21h9");
}

:global(.k790oyb6n) {
  d: path("m10 7l3-3l7 3l-7 7z");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

</style>
