<script>
import Icon from '@iconify/css-svelte';
import '../../css/c/co7xydb0j.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="co7xydb0j"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:airplay" {...props}></Icon>
