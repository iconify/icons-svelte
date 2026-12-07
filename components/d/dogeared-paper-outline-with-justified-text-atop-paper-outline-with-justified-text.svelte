<script>
import Icon from '@iconify/css-svelte';
import '../../css/d/d6useccrb.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="d6useccrb"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:dogeared-paper-outline-with-justified-text-atop-paper-outline-with-justified-text" {...props}></Icon>
