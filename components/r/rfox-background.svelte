<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><g clip-path="url(#SVGGJ5CPOeH)"><path fill="url(#SVGYyN0Bbbd)" class="r4i437pya"/><path class="cpn8lyfiw"/></g><defs><linearGradient id="SVGYyN0Bbbd" x1="5.398" x2="18.457" y1="10.906" y2="10.906" gradientUnits="userSpaceOnUse"><stop class="rlqg8eblf"/><stop offset=".495" class="on13jubrr"/></linearGradient><clipPath id="SVGGJ5CPOeH"><path class="t_ev7s-sv"/></clipPath></defs></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="token-branded:rfox-background" {...props}></Icon>
<style>
:global(.cpn8lyfiw) {
  fill: var(--svg-color--fff, #fff);
  fill-rule: evenodd;
  d: path("M5.29 10.56V4l3.252 3.355zm9.105-2.431H9.616l2.435 10.198zm-5.461.03L11.819 20l-6.026-8.765zm6.133 0L12.18 20l6.026-8.765zm3.643 2.4V4l-3.252 3.355z");
}

:global(.ft5dv1b6b) {
  fill: none;
}

:global(.on13jubrr) {
  stop-color: var(--svg-color--ed1c24, #ed1c24);
}

:global(.r4i437pya) {
  d: path("M24 0H0v24h24z");
}

:global(.rlqg8eblf) {
  stop-color: var(--svg-color--af0607, #af0607);
}

:global(.t_ev7s-sv) {
  d: path("M0 0h24v24H0z");
}

</style>
