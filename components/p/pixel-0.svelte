<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vbg3y6t9k.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="vbg3y6t9k"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:pixel-0" {...props}></Icon>
