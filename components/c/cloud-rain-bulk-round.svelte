<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="u0k3xpq5f"/><path class="dtjjsk1ro"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:cloud-rain-bulk-round" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.dtjjsk1ro) {
  d: path("M8.144 21.447a1 1 0 1 1-1.788-.894l1.5-3a1 1 0 1 1 1.788.894Zm4 0a1 1 0 1 1-1.788-.894l1.5-3a1 1 0 1 1 1.788.894Zm4 0a1 1 0 1 1-1.788-.894l1.5-3a1 1 0 1 1 1.788.894Z");
}

:global(.u0k3xpq5f) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M7 16a5 5 0 0 1-4.987-4.646a5 5 0 0 1 4.282-5.305a6.58 6.58 0 0 1 2.773-3.121a6.75 6.75 0 0 1 4.33-.792c2.381.358 4.323 1.911 5.151 4.18c.21.58.346 1.184.407 1.799A4 4 0 0 1 18 16Z");
}

</style>
