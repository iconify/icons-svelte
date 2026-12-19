<script>
import Icon from '@iconify/css-svelte';
import '../../css/x/x_dddvd5u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="x_dddvd5u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:3d" {...props}></Icon>
