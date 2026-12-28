<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="dulhtdwcr"/><path class="q164fcb3f"/><path class="xfnalcb_e"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="token-branded:allin-background" {...props}></Icon>
<style>
:global(.dulhtdwcr) {
  fill: var(--svg-color--77ebef, #77ebef);
  d: path("M24 0H0v24h24z");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.q164fcb3f) {
  fill: var(--svg-color--fff, #fff);
  fill-rule: evenodd;
  d: path("M4 19h3.955l.58-2h4.93l.58 2H18L13.225 5h-4.45zm8.5-5L11 8.955L9.5 14z");
}

:global(.t_ev7s-sv) {
  d: path("M0 0h24v24H0z");
}

:global(.xfnalcb_e) {
  fill: var(--svg-color--fff, #fff);
  d: path("M16.5 5H20v14h-3.5z");
}

</style>
