<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<g class="y9tr6bcfx"><path class="we27h8bls"/><path class="zfkjpbbvb"/><path class="r8u433bet"/><path class="yv-edrbdn"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:alpine-linux" {...props}></Icon>
<style>
:global(.r8u433bet) {
  d: path("m28.088 22.86l.64-.683l5.041 5.237c1.553 1.085 3.015.436 4.504-.556m-6.65.205L20.718 16.11L9.655 27.048");
}

:global(.we27h8bls) {
  d: path("M14.119 7.227H33.86l9.64 16.696l-9.765 16.913H14.172L4.5 24.084l9.769-16.92");
}

:global(.y9tr6bcfx) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
}

:global(.yv-edrbdn) {
  d: path("m20.69 21.135l5.81 5.833c1.81 2.06 3.38 1.191 5.123.095M20.69 21.135l-5.756 5.682c-1.192 1.255-2.507 2.258-5.279.23m9.572-2.446v4.112c-.571-.068-1.384-.061-2.961-1.148z");
}

:global(.zfkjpbbvb) {
  d: path("m25.397 20.402l3.263-3.264l9.613 9.72");
}

</style>
