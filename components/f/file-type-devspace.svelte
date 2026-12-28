<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":32,"height":32};
const content = `<path class="btjo531sz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vscode-icons:file-type-devspace" {...props}></Icon>
<style>
:global(.btjo531sz) {
  fill: var(--svg-color--2156f2, #2156f2);
  d: path("M8.091 9.091V2.364h8.273C23.895 2.364 30 8.469 30 16s-6.105 13.636-13.636 13.636H2v-6.909h6.091v-6.818h6.636V9.091z");
}

</style>
