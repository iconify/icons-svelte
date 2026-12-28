<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="jhy0_rbnw"/><path class="e8qphwbni"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="token-branded:floor-background" {...props}></Icon>
<style>
:global(.e8qphwbni) {
  fill: var(--svg-color--fff, #fff);
  d: path("M4 11.059h16v1.882H4z");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.jhy0_rbnw) {
  fill: var(--svg-color--00f3d5, #00f3d5);
  d: path("M24 0H0v24h24z");
}

:global(.t_ev7s-sv) {
  d: path("M0 0h24v24H0z");
}

</style>
