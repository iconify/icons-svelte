<script>
import Icon from '@iconify/css-svelte';
import '../../css/y/yv6_vpwbx.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="yv6_vpwbx"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:layout-2-rows-top" {...props}></Icon>
