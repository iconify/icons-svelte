<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="u0y8l5j2e"/><path clip-rule="evenodd" class="io2l6lw0k"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:glass-circle-sharp-duotone" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.io2l6lw0k) {
  fill-rule: evenodd;
  d: path("M23 14.5C23 19.1944 19.1944 23 14.5 23C9.8056 23 6 19.1944 6 14.5C6 9.8056 9.8056 6 14.5 6C19.1944 6 23 9.8056 23 14.5ZM15 10.7583L15 15L10.7583 15L10.7583 17L16 17C16.5523 17 17 16.5523 17 16L17 10.7583Z");
}

:global(.u0y8l5j2e) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M2 1L16 1C16.5523 1 17 1.4477 17 2L17 16C17 16.5523 16.5523 17 16 17L2 17C1.4477 17 1 16.5523 1 16L1 2C1 1.4477 1.4477 1 2 1Z");
}

</style>
