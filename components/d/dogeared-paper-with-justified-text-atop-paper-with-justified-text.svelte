<script>
import Icon from '@iconify/css-svelte';
import '../../css/m/mf7txso7q.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="mf7txso7q"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:dogeared-paper-with-justified-text-atop-paper-with-justified-text" {...props}></Icon>
