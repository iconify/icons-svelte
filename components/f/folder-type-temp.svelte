<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":32,"height":32};
const content = `<path class="cb7__hbyb"/><g class="gh266k_1q"><path class="x--ikdbph"/><path class="sv4-mfbsz"/><path class="grh5nqbkh"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vscode-icons:folder-type-temp" {...props}></Icon>
<style>
:global(.cb7__hbyb) {
  fill: var(--svg-color--34756b, #34756b);
  d: path("M27.5 5.5h-9.3l-2.1 4.2H4.4v16.8h25.2v-21Zm0 4.2h-8.2l1.1-2.1h7.1Z");
}

:global(.gh266k_1q) {
  fill: var(--svg-color--5fc1b3, #5fc1b3);
}

:global(.grh5nqbkh) {
  d: path("M26.42 20.8h-6.68a.75.75 0 0 1-.75-.74v-1.07h7.43a.75.75 0 0 1 .75.75v.32a.75.75 0 0 1-.75.75");
}

:global(.sv4-mfbsz) {
  d: path("M20.8 20.8h-1.06a.75.75 0 0 1-.75-.74v-6.68a.75.75 0 0 1 .75-.75h.32a.75.75 0 0 1 .75.75Z");
}

:global(.x--ikdbph) {
  d: path("M19.9 29.9a10 10 0 1 1 10-10a10 10 0 0 1-10 10m0-18.18a8.18 8.18 0 1 0 8.18 8.18a8.2 8.2 0 0 0-8.18-8.18");
}

</style>
