<script>
import Icon from '@iconify/css-svelte';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":16,"height":16};
const content = `<path class="qsb_ih07i"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fluent:rectangle-portrait-slash-16-filled" {...props}></Icon>
<style>
:global(.qsb_ih07i) {
  fill: currentColor;
  d: path("M12.628 2.192c.234.381.372.828.372 1.308v9a2.5 2.5 0 0 1-2.5 2.5h-5a2.5 2.5 0 0 1-1.428-.45zM10.5 1c.53 0 1.022.166 1.427.448L3.37 13.807A2.5 2.5 0 0 1 3 12.5v-9A2.5 2.5 0 0 1 5.5 1z");
}

</style>
