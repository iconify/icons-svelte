<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="wirpkt6ur"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="coolicons:lectern-fill-sharp" {...props}></Icon>
<style>
:global(.wirpkt6ur) {
  fill: currentColor;
  d: path("m13.932 4.518l2.775 2.775A1 1 0 0 1 17 8v2h4a1 1 0 0 1 .894 1.447L20.618 14H3.382l-1.276-2.553A1 1 0 0 1 3 10h12V8.414l-2.482-2.482a2 2 0 1 1 1.414-1.414M16 20h2a1 1 0 0 1 0 2H6a1 1 0 0 1 0-2h2v-4h8Z");
}

</style>
