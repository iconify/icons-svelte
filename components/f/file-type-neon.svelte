<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":32,"height":32};
const content = `<path class="x9jsvlb1j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vscode-icons:file-type-neon" {...props}></Icon>
<style>
:global(.x9jsvlb1j) {
  fill: var(--svg-color--34d59a, #34d59a);
  d: path("M29.77 2v28l-10.75-9.5v9.32H2.22V2zM5.61 26.45h10.04V13.08L26.4 22.6V5.4L5.6 5.37z");
}

</style>
