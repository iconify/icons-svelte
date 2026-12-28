<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="errpswf4y"/><path class="q4i2uutea"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="token-branded:vpad-background" {...props}></Icon>
<style>
:global(.errpswf4y) {
  fill: var(--svg-color--68ffd2, #68ffd2);
  d: path("M24 0H0v24h24z");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.q4i2uutea) {
  fill: var(--svg-color--000, #000);
  fill-rule: evenodd;
  d: path("m4 5l8 14l8-14zm4.42 2.5l1.255 2.34L8.5 11.5h2.135L12 14l3.425-6.5z");
}

:global(.t_ev7s-sv) {
  d: path("M0 0h24v24H0z");
}

</style>
