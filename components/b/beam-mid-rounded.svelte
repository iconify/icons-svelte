<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="m4ukiibcp"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="material-symbols-light:beam-mid-rounded" {...props}></Icon>
<style>
:global(.m4ukiibcp) {
  fill: currentColor;
  d: path("M20 12q0 1.306-.153 2.448q-.153 1.143-.432 2.168q-.192.696-.81 1.04t-1.32.21L5.292 15.477q-.565-.125-.928-.562T4 13.887v-3.793q0-.59.364-1.028t.928-.562l11.974-2.388q.701-.137 1.317.211q.615.348.833 1.039q.273 1.019.428 2.168Q20 10.683 20 12");
}

</style>
