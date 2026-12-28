<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="fs7765ble"/><path class="uywnjpbas"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="token-branded:para-swap-background" {...props}></Icon>
<style>
:global(.fs7765ble) {
  fill: var(--svg-color--2669f5, #2669f5);
  d: path("M24 0H0v24h24z");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.t_ev7s-sv) {
  d: path("M0 0h24v24H0z");
}

:global(.uywnjpbas) {
  fill: var(--svg-color--fff, #fff);
  d: path("M20 18.399L12.6 5.6L5.2 18.4zM7.4 11.6l3.4-5.999H4zm9.578 5.105H8.222L12.6 9.134z");
}

</style>
