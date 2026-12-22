<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="o43_-oz4p"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:cards-fill-sharp" {...props}></Icon>
<style>
:global(.o43_-oz4p) {
  fill: currentColor;
  d: path("M21.196 4.177a1 1 0 0 1 .785 1.176l-2.55 12.748a.999.999 0 1 1-1.961-.392l2.353-11.767l-9.806-1.961a1.001 1.001 0 0 1 .393-1.962ZM2 21V8a1 1 0 0 1 1-1h11a1 1 0 0 1 1 1v13a1 1 0 0 1-1 1H3a1 1 0 0 1-1-1");
}

</style>
