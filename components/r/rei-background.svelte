<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path class="woz63cc6o"/><path class="sy8gvm7lb"/></g><defs><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="token-branded:rei-background" {...props}></Icon>
<style>
:global(.ft5dv1b6b) {
  fill: none;
}

:global(.sy8gvm7lb) {
  fill: var(--svg-color--fff, #fff);
  d: path("M13.342 11.396c0 .333-.3.603-.67.603h-2.014v-1.205h2.013c.37 0 .67.27.67.602M20 12a8 8 0 1 1-16 0a8 8 0 0 1 16 0m-5.065 1.646c.67-.552 1.094-1.343 1.094-2.223c0-1.666-1.503-3.016-3.356-3.016h-4.7v7.19h2.685v-1.164h2.035l.7 1.16h2.634z");
}

:global(.t_ev7s-sv) {
  d: path("M0 0h24v24H0z");
}

:global(.woz63cc6o) {
  fill: var(--svg-color--2116e5, #2116e5);
  d: path("M24 0H0v24h24z");
}

</style>
