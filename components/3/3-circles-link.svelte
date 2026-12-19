<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vht8i_3dq.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vht8i_3dq"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="qingicon:3-circles-link" {...props}></Icon>
