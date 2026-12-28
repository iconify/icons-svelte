<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="ceb3t7bpp"/><path class="e5omgrurr"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="token-branded:stfx-background" {...props}></Icon>
<style>
:global(.ceb3t7bpp) {
  fill: var(--svg-color--00dd73, #00dd73);
  d: path("M24 0H0v24h24z");
}

:global(.e5omgrurr) {
  fill: var(--svg-color--fff, #fff);
  d: path("m12 5.75l8 12.5H4z");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.t_ev7s-sv) {
  d: path("M0 0h24v24H0z");
}

</style>
