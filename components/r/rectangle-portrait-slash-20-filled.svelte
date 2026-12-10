<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":20,"height":20};
const content = `<path class="rdkjhvugc"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fluent:rectangle-portrait-slash-20-filled" {...props}></Icon>
<style>
:global(.rdkjhvugc) {
  fill: currentColor;
  d: path("M15.5 3.344c.315.475.5 1.043.5 1.656v10a3 3 0 0 1-3 3H7a3 3 0 0 1-1.803-.606zM13 2c.677 0 1.3.227 1.802.605L4.499 16.655A3 3 0 0 1 4 15V5a3 3 0 0 1 3-3z");
}

</style>
