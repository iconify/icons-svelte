<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yv9xvfb8z.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":512,"height":512};
const content = `<path class="yv9xvfb8z"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="thesvg-color:zoho-desk" {...props}></Icon>
