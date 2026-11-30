<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="slv365_-o"/><path class="vdd8hwbzd"/><path class="owfysh-uj"/><path class="c5loynb4b"/><path class="c_q-5vbbs"/><path class="rvuaaubrl"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="solar:database-minus-broken" {...props}></Icon>
<style>
:global(.c_q-5vbbs) {
  d: path("M13.1537 21.9587C12.777 21.9859 12.3918 22 12 22C7.5817 22 4 20.2091 4 18");
}

:global(.c5loynb4b) {
  d: path("M20 12C20 14.2091 16.4183 16 12 16C7.5817 16 4 14.2091 4 12");
}

:global(.hntgybcog) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--1-5px, 1.5px);
}

:global(.owfysh-uj) {
  d: path("M4 6C4 8.2091 7.5817 10 12 10C16.4183 10 20 8.2091 20 6C20 3.7909 16.4183 2 12 2C7.5817 2 4 3.7909 4 6Z");
}

:global(.rvuaaubrl) {
  d: path("M15.7998 20.25H19.9998");
}

:global(.slv365_-o) {
  d: path("M4 18V6");
}

:global(.vdd8hwbzd) {
  d: path("M20 12V17.1");
}

</style>
