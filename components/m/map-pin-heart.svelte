<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/xk2fwgbck.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":256,"height":256};
const content = `<path class="xk2fwgbck"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pullo:map-pin-heart" {...props}></Icon>
