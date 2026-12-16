<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<g class="y9tr6bcfx"><g transform="rotate(-35 24 24)"><rect class="czdocj6ar"/><path class="s88o0abab"/><rect class="a74pm8byd"/><rect class="cboff3byk"/></g><path class="yew9-qbnc"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:tellyscope" {...props}></Icon>
<style>
:global(.a74pm8byd) {
  width: 15px;
  height: 15px;
  x: 23.15px;
  y: 15.45px;
  rx: 3.2px;
}

:global(.cboff3byk) {
  width: 9.6px;
  height: 9.6px;
  x: 25.85px;
  y: 18.15px;
  rx: 1.6px;
}

:global(.czdocj6ar) {
  width: 3px;
  height: 5.2px;
  x: 7.85px;
  y: 20.35px;
  rx: 1.1px;
}

:global(.s88o0abab) {
  d: path("m12.95 20.19l8.1-1.68q.8-.16.8.64v7.6q0 .8-.8.64l-8.1-1.68q-.8-.16-.8-.96v-3.6q0-.8.8-.96");
}

:global(.y9tr6bcfx) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.yew9-qbnc) {
  d: path("m19 30.42l-4 8.78m6.19-9.72l4.01 9.72");
}

</style>
