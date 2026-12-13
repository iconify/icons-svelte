<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="v9907ia6w"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="material-symbols-light:beam-high-sharp" {...props}></Icon>
<style>
:global(.v9907ia6w) {
  fill: currentColor;
  d: path("M20 12q0 2.494-.587 4.656t-1.607 3.442L4 15.162V8.819l13.806-4.917q1.019 1.28 1.607 3.442T20 12");
}

</style>
