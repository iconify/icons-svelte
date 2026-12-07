<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wqe9s_ntf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="wqe9s_ntf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:pixel-unicycle" {...props}></Icon>
