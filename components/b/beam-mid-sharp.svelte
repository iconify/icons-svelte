<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="k0hgc59na"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="material-symbols-light:beam-mid-sharp" {...props}></Icon>
<style>
:global(.k0hgc59na) {
  fill: currentColor;
  d: path("M20 12q0 1.844-.293 3.388t-.813 2.8L4 15.21V8.77l14.894-2.979q.514 1.247.81 2.797T20 12");
}

</style>
