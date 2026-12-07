<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":32,"height":32};
const content = `<defs><linearGradient id="SVGyYW1DbKD" y2="1"><stop class="wp98xe0fc"/><stop offset="1" class="clvtmxbka"/></linearGradient><linearGradient id="SVGf3DxIALC" x2="0" y2="1"><stop class="ni69ebbmp"/><stop offset="1" class="t4z2pwd1t"/></linearGradient><linearGradient id="SVGgLXzVUnC"><stop class="k05n1gbkm"/><stop offset="1" class="txm75ac0u"/></linearGradient><linearGradient id="SVGV8OaqcCF" x2="0" y2="1"><stop class="z_4m6ybwr"/><stop offset=".5" class="stui2mbih"/><stop offset=".5" class="k05n1gbkm"/><stop offset="1" class="txm75ac0u"/></linearGradient><clipPath id="SVGnv23Jbub"><circle class="lmh4whbrs"/></clipPath></defs><circle fill="url(#SVGyYW1DbKD)" class="lmh4whbrs"/><rect class="quras4b7v"/><circle class="hkybvyu3g"/><circle class="n5go8wr1c"/><g clip-path="url(#SVGnv23Jbub)"><path fill="url(#SVGf3DxIALC)" transform="translate(4.94 5.39)scale(.4625)" class="udxjefb-v"/><path class="o8o8vgxoj"/><path class="w7qf0vm5h"/><path fill="url(#SVGgLXzVUnC)" transform="translate(4.94 5.39)scale(.4625)" class="mu7aobvbq"/></g><rect class="dqixzzb5r"/><circle class="tdjfkq_vk"/><circle stroke="url(#SVGV8OaqcCF)" class="ad8i9n40x"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="vscode-icons:file-type-lighthouse" {...props}></Icon>
<style>
:global(.ad8i9n40x) {
  cx: 16px;
  cy: 16px;
  r: 13.95px;
  fill: none;
  stroke-width: var(--svg-stroke-width--0-1px, 0.1px);
}

:global(.clvtmxbka) {
  stop-color: var(--svg-color--002fbf, #002fbf);
}

:global(.dqixzzb5r) {
  width: 5.74px;
  height: 3.96px;
  x: 8.45px;
  y: 15.09px;
  fill: var(--svg-color--fafafa, #fafafa);
  rx: 1.98px;
}

:global(.hkybvyu3g) {
  cx: 25.22px;
  cy: 13.58px;
  r: 1.74px;
  fill: var(--svg-color--eaeaea, #eaeaea);
}

:global(.k05n1gbkm) {
  stop-opacity: 0;
}

:global(.lmh4whbrs) {
  cx: 16px;
  cy: 16px;
  r: 14px;
}

:global(.mu7aobvbq) {
  d: path("M24 0v56.02H7.22L12.5 23H8v-6h5V7.06z");
}

:global(.n5go8wr1c) {
  cx: 21.98px;
  cy: 12.73px;
  r: 2.59px;
  fill: var(--svg-color--eee, #eee);
}

:global(.ni69ebbmp) {
  stop-color: var(--svg-color--f4623f, #f4623f);
}

:global(.o8o8vgxoj) {
  fill: var(--svg-color--fff286, #fff286);
  d: path("M18.35 13.25V10.1l-2.3-1.47l-2.32 1.49v3.13z");
}

:global(.quras4b7v) {
  width: 3.23px;
  height: 3.48px;
  x: 21.98px;
  y: 11.84px;
  fill: var(--svg-color--eaeaea, #eaeaea);
  rx: 1.7px;
}

:global(.stui2mbih) {
  stop-color: var(--svg-color--fff, #fff);
  stop-opacity: 0;
}

:global(.t4z2pwd1t) {
  stop-color: var(--svg-color--f44a20, #f44a20);
}

:global(.tdjfkq_vk) {
  cx: 8.45px;
  cy: 16.08px;
  r: 2.97px;
  fill: var(--svg-color--fff, #fff);
}

:global(.txm75ac0u) {
  stop-opacity: 0.07;
}

:global(.udxjefb-v) {
  d: path("m24 0l11 7v10h5v6h-4.5l5.28 33.02H7.22L12.5 23H8v-6h5V7.06z");
}

:global(.w7qf0vm5h) {
  fill: var(--svg-color--fff, #fff);
  d: path("M18.76 17.65L13 19.74l-.67 4.19l6.94-2.55z");
}

:global(.wp98xe0fc) {
  stop-color: var(--svg-color--234dc8, #234dc8);
}

:global(.z_4m6ybwr) {
  stop-color: var(--svg-color--fff, #fff);
  stop-opacity: 0.2;
}

</style>
