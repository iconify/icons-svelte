<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":32,"height":32};
const content = `<path class="swgwjrbrn"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vscode-icons:file-type-vagrant" {...props}></Icon>
<style>
:global(.swgwjrbrn) {
  fill: var(--svg-color--1868f2, #1868f2);
  d: path("M2 3.12h9.33v6.8l9.34 18.96h-9.34L2 9.92zm18.67 6.8v-6.8H30v6.8l-8.54 17.34l-4.67-9.48z");
}

</style>
