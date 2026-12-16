<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="yjdw7wb-b"/><path class="ihmwzxbti"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="keyline-icons:orb-wave-sharp-duotone" {...props}></Icon>
<style>
:global(.cuyn6tgcc) {
  fill: currentColor;
}

:global(.ihmwzxbti) {
  d: path("M1.6634 15.7622C0.7024 13.1219 2.6482 10 6.2729 10C8.3997 10 10.3246 11.0676 12 12C13.6754 12.9324 15.6003 14 17.7271 14C21.3518 14 23.2976 10.8781 22.3366 8.2378C22.7755 9.4436 23 10.7168 23 12C23 18.0751 18.0751 23 12 23C7.3756 23 3.245 20.1077 1.6634 15.7622Z");
}

:global(.yjdw7wb-b) {
  fill-opacity: var(--svg-fill-opacity--0-4, 0.4);
  d: path("M23 12C23 18.0751 18.0751 23 12 23C5.9249 23 1 18.0751 1 12C1 5.9249 5.9249 1 12 1C18.0751 1 23 5.9249 23 12Z");
}

</style>
