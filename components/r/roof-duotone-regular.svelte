<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<g class="nrj6p8qat"><path class="tvaotkb1h"/><path class="lomzz5abh"/><path class="l01wrb87q"/><path class="xtpdjx99u"/></g>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="iconmind:roof-duotone-regular" {...props}></Icon>
<style>
:global(.l01wrb87q) {
  d: path("M7 10.5h10");
}

:global(.lomzz5abh) {
  d: path("m2 15.5 10 -10 10 10Z");
}

:global(.nrj6p8qat) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  stroke-width: var(--svg-stroke-width--2px, 2px);
}

:global(.tvaotkb1h) {
  fill: currentColor;
  d: path("m2 15.5 10 -10 10 10Z");
  opacity: var(--svg-opacity--0-2, 0.2);
  stroke: none;
}

:global(.xtpdjx99u) {
  d: path("M12 10.5v5");
}

</style>
