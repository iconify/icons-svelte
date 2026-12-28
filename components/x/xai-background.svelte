<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="x_xyf6b3l"/><path class="sh39zacpd"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="token-branded:xai-background" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.sh39zacpd) {
  fill: var(--svg-color--fff, #fff);
  fill-rule: evenodd;
  d: path("M15.26 16.192H8.74l2.323-4.026l-1.58-2.735L4 18.928h16L12 5.072l-1.58 2.736z");
}

:global(.t_ev7s-sv) {
  d: path("M0 0h24v24H0z");
}

:global(.x_xyf6b3l) {
  fill: var(--svg-color--ff253a, #ff253a);
  d: path("M24 0H0v24h24z");
}

</style>
