<script>
import Icon from '@iconify/css-svelte';
import '../../css/v/vxwys7-ku.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":24,"height":24};
const content = `<path class="vxwys7-ku"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="fmicon:chainlink-link" {...props}></Icon>
