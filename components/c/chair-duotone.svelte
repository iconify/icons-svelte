<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="rzyu1bb2b"/><path class="hgpay3bwd"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:chair-duotone" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.hgpay3bwd) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M5 15a2 2 0 0 1 2-2h10a2 2 0 1 1 0 4H7a2 2 0 0 1-2-2m2 2v4m10-4v4M7 13l.82-8.199A2 2 0 0 1 9.81 3h4.38a2 2 0 0 1 1.99 1.801L17 13");
}

:global(.rzyu1bb2b) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("m7 13l.82-8.199A2 2 0 0 1 9.81 3h4.38a2 2 0 0 1 1.99 1.801L17 13a2 2 0 1 1 0 4H7a2 2 0 1 1 0-4");
}

</style>
