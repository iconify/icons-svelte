<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="tckc00nel"/><path class="ijj4fhkxg"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:shopping-bag-check-bulk-round" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.ijj4fhkxg) {
  d: path("M8.464 3.464A5.002 5.002 0 0 1 17 7a1 1 0 0 1-2 0a3 3 0 1 0-6 0a1 1 0 0 1-2 0a5 5 0 0 1 1.464-3.536m1.243 9.829L11 14.586l3.293-3.293a.999.999 0 1 1 1.414 1.414l-4 4a1 1 0 0 1-1.414 0l-2-2a.999.999 0 1 1 1.414-1.414");
}

:global(.tckc00nel) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M4 11a5 5 0 0 1 5-5h6a5 5 0 0 1 5 5v6a5 5 0 0 1-1.464 3.536A5 5 0 0 1 15 22H9a5 5 0 0 1-5-5Z");
}

</style>
