<script>
import Icon from '@iconify/css-svelte';
import '../../css/g/gk6m5nmgf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":15,"height":15};
const content = `<path class="gk6m5nmgf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="pinhead:sad-face-in-circle-outline" {...props}></Icon>
