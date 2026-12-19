<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vxd_1ab3u.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vxd_1ab3u"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:tree-pine" {...props}></Icon>
