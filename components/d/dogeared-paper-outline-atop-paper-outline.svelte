<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yk396wbsy.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="yk396wbsy"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:dogeared-paper-outline-atop-paper-outline" {...props}></Icon>
