<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":48,"height":48};
const content = `<path class="r17bhhb9u"/><path class="b70292bdj"/><path class="uve3rkknl"/><path class="lpu7lr8hf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="arcticons:buildcores" {...props}></Icon>
<style>
:global(.b70292bdj) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("m24.941 43.5l16.781-10.515V15.109L22.53 4.5L6.278 14.684V33.61z");
}

:global(.lpu7lr8hf) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M22.53 17.012V8.537L9.159 16.919v15.964l7.896-4.954");
}

:global(.r17bhhb9u) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M38.314 15.591L24.941 23.97v15.97l13.373-8.379z");
}

:global(.uve3rkknl) {
  fill: none;
  stroke: currentColor;
  stroke-linecap: round;
  stroke-linejoin: round;
  d: path("M30.426 20.531v-8.463l-13.371 8.371v15.975l7.883-4.943");
}

</style>
