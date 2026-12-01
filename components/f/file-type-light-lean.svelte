<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":32,"height":32};
const content = `<path class="vig4pie1n"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vscode-icons:file-type-light-lean" {...props}></Icon>
<style>
:global(.vig4pie1n) {
  fill: none;
  stroke: var(--svg-color--000, #000);
  stroke-width: var(--svg-stroke-width--1-99px, 1.99px);
  d: path("M3.06 2.81L16 27.7L28.94 2.8M10.03 15.75h11.94");
}

</style>
