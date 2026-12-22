<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wwz_lnbqr"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:rollback-fill-sharp" {...props}></Icon>
<style>
:global(.wwz_lnbqr) {
  fill: currentColor;
  d: path("M6.707 5.707L5.414 7H10a1 1 0 0 1 1 1v5h5a1 1 0 0 1 1 1v5h4a1 1 0 0 1 0 2h-5a1 1 0 0 1-1-1v-5h-5a1 1 0 0 1-1-1V9H5.414l1.293 1.293a.999.999 0 1 1-1.414 1.414l-3-3a1 1 0 0 1 0-1.414l3-3a.999.999 0 1 1 1.414 1.414");
}

</style>
