<script>
import Icon from '@iconify/css-svelte';
import '../../css/w/wy9577onf.css';
import '../../css/n/nimp79szz.css';
import '../../css/x/x684ewb-b.css';

/** @type {{width?: string; height?: string;}} */
let {width, height, ...props} = $props();

const viewBox = {"width":128,"height":128};
const content = `<path class="wy9577onf"/><path class="nimp79szz"/><path class="x684ewb-b"/>`;
</script>
<Icon width={width} height={height} viewBox={viewBox} content={content} fallback="devicon:gstreamer" {...props}></Icon>
