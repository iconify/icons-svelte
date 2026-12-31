<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="u8258pcjd"/><path class="us6snibas"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:hand-truck-duotone" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.u8258pcjd) {
  fill: currentColor;
  fill-opacity: var(--svg-fill-opacity--0-2, 0.2);
  d: path("M14.277 13.499a1 1 0 0 1-.765-.025a1 1 0 0 1-.522-.56l-2.107-5.618a1 1 0 0 1 .585-1.288l5.618-2.106a1 1 0 0 1 1.288.585l2.106 5.618c.093.248.084.523-.025.765c-.11.241-.312.429-.56.522l-2.809 1.054Z");
}

:global(.us6snibas) {
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
  d: path("M3 3h.614a2 2 0 0 1 1.873 1.298l4.81 12.83m2.576 1.17l7.49-2.81M9 19a2 2 0 1 0 4 0a2 2 0 0 0-4 0m8.086-6.554l2.81-1.054a1 1 0 0 0 .584-1.287l-2.106-5.618a1 1 0 0 0-1.288-.585l-5.618 2.106a1 1 0 0 0-.585 1.288l2.107 5.618a1 1 0 0 0 1.287.585z");
}

</style>
