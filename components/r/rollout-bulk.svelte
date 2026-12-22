<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="tpjn8cgwd"/><path class="veizsvbta"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:rollout-bulk" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.tpjn8cgwd) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M21.707 7.293a1 1 0 0 1 0 1.414l-3 3a1 1 0 0 1-1.414-1.414L19.586 8l-2.293-2.293a1 1 0 0 1 1.414-1.414Z");
}

:global(.veizsvbta) {
  d: path("M7 19v-4a2 2 0 0 1 2-2h4V9a2 2 0 0 1 2-2h6a1 1 0 0 1 0 2h-6v4a2 2 0 0 1-2 2H9v4a2 2 0 0 1-2 2H3a1 1 0 0 1 0-2Z");
}

</style>
