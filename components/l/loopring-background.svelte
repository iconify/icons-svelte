<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="vmfev6bhz"/><path class="emw3rkb8k"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="token-branded:loopring-background" {...props}></Icon>
<style>
:global(.emw3rkb8k) {
  fill: var(--svg-color--fff, #fff);
  d: path("M9.327 5.882v12.234L4 13.771zm0 12.236l5.026-4.345l-1.462-2.296H20z");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.t_ev7s-sv) {
  d: path("M0 0h24v24H0z");
}

:global(.vmfev6bhz) {
  fill: var(--svg-color--1f63ff, #1f63ff);
  d: path("M24 0H0v24h24z");
}

</style>
