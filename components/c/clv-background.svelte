<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="rj7i_vbvy"/><path class="l2hm17bbb"/><path class="l6ktxey1k"/><path class="n-1_6qkmh"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="token-branded:clv-background" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.l2hm17bbb) {
  fill: var(--svg-color--fff, #fff);
  d: path("M12 8a4 4 0 1 0-8 0a4 4 0 0 0 8 0");
}

:global(.l6ktxey1k) {
  fill: var(--svg-color--fff, #fff);
  d: path("M12 16a4 4 0 1 0-8 0a4 4 0 0 0 8 0m8-8a4 4 0 1 0-8 0a4 4 0 0 0 8 0");
}

:global(.n-1_6qkmh) {
  fill: var(--svg-color--fff, #fff);
  d: path("M20 16a4 4 0 1 0-8 0a4 4 0 0 0 8 0");
}

:global(.rj7i_vbvy) {
  fill: var(--svg-color--50c07c, #50c07c);
  d: path("M24 0H0v24h24z");
}

:global(.t_ev7s-sv) {
  d: path("M0 0h24v24H0z");
}

</style>
