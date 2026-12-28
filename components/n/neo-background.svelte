<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="gr8o02b7c"/><path class="uaymm8bfn"/><path class="ufb1gdceo"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="token-branded:neo-background" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.gr8o02b7c) {
  fill: var(--svg-color--00e599, #00e599);
  d: path("M24 0H0v24h24z");
}

:global(.t_ev7s-sv) {
  d: path("M0 0h24v24H0z");
}

:global(.uaymm8bfn) {
  fill: var(--svg-color--fff, #fff);
  d: path("m11.294 20l-6.118-2.541V6.87L13.332 4l5.402 2.513l-7.44 2.663z");
}

:global(.ufb1gdceo) {
  fill: var(--svg-color--fff, #fff);
  d: path("m18.823 17.176l-7.058-2.899V9.571l7.058-2.626z");
}

</style>
