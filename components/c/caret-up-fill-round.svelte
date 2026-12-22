<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k20dsztfj"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:caret-up-fill-round" {...props}></Icon>
<style>
:global(.k20dsztfj) {
  fill: currentColor;
  d: path("M15 15H9a1.416 1.416 0 0 1-1-2.414L10.586 10a2 2 0 0 1 2.828 0L16 12.586A1.416 1.416 0 0 1 15 15");
}

</style>
