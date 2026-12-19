<script>
import Icon from '@iconify/css-svelte';
import '../../css/z/zv8hd9vgf.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="zv8hd9vgf"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:bandaids-2" {...props}></Icon>
