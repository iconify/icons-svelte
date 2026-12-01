<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":32,"height":32};
const content = `<defs><linearGradient id="SVGlXKITdib" x1="44.08" x2="22.89" y1="49.98" y2="20.89" gradientUnits="userSpaceOnUse"><stop offset="0"/><stop offset="1" class="vc--wpv5i"/></linearGradient></defs><path class="aqyi05bvb"/><path fill="url(#SVGlXKITdib)" transform="translate(-.49)" class="q4efucbmz"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vscode-icons:folder-type-vercel" {...props}></Icon>
<style>
:global(.aqyi05bvb) {
  fill: var(--svg-color--52525b, #52525b);
  d: path("M27.5 5.5h-9.3l-2.1 4.2H4.4v16.8h25.2v-21Zm0 4.2h-8.2l1.1-2.1h7.1Z");
}

:global(.q4efucbmz) {
  d: path("m22.01 14.09l8.38 14.9H13.63z");
}

:global(.vc--wpv5i) {
  stop-color: var(--svg-color--fff, #fff);
}

</style>
