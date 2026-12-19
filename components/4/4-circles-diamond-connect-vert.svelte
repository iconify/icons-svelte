<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yd1i3jb6u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yd1i3jb6u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:4-circles-diamond-connect-vert" {...props}></Icon>
