<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="y8siktbil"/><path class="u82lr5bax"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="token-branded:move-background" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.t_ev7s-sv) {
  d: path("M0 0h24v24H0z");
}

:global(.u82lr5bax) {
  fill: var(--svg-color--fff, #fff);
  d: path("M4 12h3.097v6.194H4zm3.097 0h3.613v6.194h3.096v-9.29h-6.71zm6.71-6.193v3.096h3.096v9.29H20V5.808z");
}

:global(.y8siktbil) {
  fill: var(--svg-color--6fe9b1, #6fe9b1);
  d: path("M24 0H0v24h24z");
}

</style>
