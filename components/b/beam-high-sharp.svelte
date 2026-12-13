<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="i-ipr9b3r"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="material-symbols:beam-high-sharp" {...props}></Icon>
<style>
:global(.i-ipr9b3r) {
  fill: currentColor;
  d: path("M21 12q0 2.725-.712 5.175t-1.963 4L3 15.7V8.3l15.325-5.475q1.25 1.55 1.963 4T21 12");
}

</style>
