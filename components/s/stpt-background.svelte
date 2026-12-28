<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="of6xb1vwi"/><path class="yjlt9ac3b"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="token-branded:stpt-background" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.of6xb1vwi) {
  fill: var(--svg-color--24aae1, #24aae1);
  d: path("M24 0H0v24h24z");
}

:global(.t_ev7s-sv) {
  d: path("M0 0h24v24H0z");
}

:global(.yjlt9ac3b) {
  fill: var(--svg-color--fff, #fff);
  d: path("M18.5 4H12l-6.5 8H12zm0 8H12l-6.5 8H12z");
}

</style>
